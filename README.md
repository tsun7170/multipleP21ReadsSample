# multipleP21ReadsSample

A Swift sample code to reads ISO 10303-21 exchange structures (STEP P21 files for AP242) split into multiple files using [external references](https://www.mbx-if.org/home/cax/recpractices/ "CAx Recommended Practices") approach.

by Tsutomu Yoshida, Minokamo Japan.



## swift STEP code suite
* [SwiftSDAIcore](https://github.com/tsun7170/SwiftSDAIcore) Swift SDAI runtime environment

* [SwiftSDAIap242ed4](https://github.com/tsun7170/SwiftSDAIap242ed4) Swift translated AP242 schema definition (ed4)
* *[SwiftSDAIap242](https://github.com/tsun7170/SwiftSDAIap242 "HISTORICAL ISO 10303-242:2020") Swift translated AP242 schema definition (ed2) **HISTORICAL** *

* [SwiftAP242PDMkit](https://github.com/tsun7170/SwiftAP242PDMkit) Swift implementation of PDM schema usage guide

* [simpleP21ReadSample](https://github.com/tsun7170/simpleP21ReadSample) Single P21 file reading and validation sample code

* **[multipleP21ReadsSample](https://github.com/tsun7170/multipleP21ReadsSample) Tree of P21 files reading and validation sample code**

* [STEPswiftcode/exp2swift](https://github.com/tsun7170/STEPswiftcode) EXPRESS to Swift translator


## Development environment
* Xcode version 26.4
* macOS Tahoe 26.3.1(a)


## Code Walkthrough (`multipleP21ReadsSample`)

`multipleP21ReadsSample` demonstrates how the Swift STEP suite (`SwiftSDAIcore`, `SwiftSDAIap242ed4`, and `SwiftAP242PDMkit`) handles multi-file STEP assemblies with external file references—concurrently decoding a master Part 21 file and its nested sub-component files within a designated `umbrellaFolder` into a unified SDAI `SchemaInstance`, inspecting cross-file shape linkages, and running schema-wide EXPRESS validation.

### 1. Open an SDAI Session & Repository

SDAI operations execute inside an `SdaiSession` connected to an `SdaiRepository`, using Swift `async/await` transaction boundaries (`performTransactionRW`, `performTransactionRO`, and `performTransactionVA`).

```swift
import Foundation
import SwiftSDAIcore
import SwiftSDAIap242ed4
import SwiftAP242PDMkit

typealias ap242 = ap242ed4

// Define the root (master) assembly STEP file and the enclosing umbrella directory
let umbrella = URL(fileURLWithPath: testDataFolder)
let url = URL(fileURLWithPath: testDataFolder + "CAx STEP FILE LIBRARY/s1-c5-214/s1-c5-214.stp")

// Create an in-memory SDAI repository and open a session
let repository = SDAISessionSchema.SdaiRepository(name: "example", description: "example repository")
let session = SDAI.openSession(knownServers: [repository])
session.open(repository: repository)
```

### 2. Concurrently Decode Master & Referenced Part 21 Files (`performTransactionRW`)

Inside a read-write transaction, `ExternalReferenceLoader` discovers external file references starting from `masterFile` (bounded by `umbrellaFolder`), decodes all referenced `.stp` files concurrently via `decodeConcurrently(transaction:)`, and registers every resulting `SdaiModel` into a single `SchemaInstance` so cross-file references resolve seamlessly.

```swift
let disposition = await session.performTransactionRW { transaction in
    // Map supported STEP schema OIDs (AP242, AP203, AP214) to the compiled Swift AP242 schema
    let schemaList: P21Decode.SchemaList = [
        "AP242_MANAGED_MODEL_BASED_3D_ENGINEERING_MIM_LF { 1 0 10303 442 4 1 4 }": ap242.self,
        "AP242_MANAGED_MODEL_BASED_3D_ENGINEERING_MIM_LF { 1 0 10303 442 1 1 4 }": ap242.self,
        "AP203_CONFIGURATION_CONTROLLED_3D_DESIGN_OF_MECHANICAL_PARTS_AND_ASSEMBLIES_MIM_LF { 1 0 10303 403 3 1 4}": ap242.self,
        "AUTOMOTIVE_DESIGN { 1 0 10303 214 1 1 1 1 }": ap242.self,
    ]

    // Initialize the loader with the master assembly file and umbrella directory, then decode concurrently
    let loader = ExternalReferenceLoader(
        repository: repository,
        schemaList: schemaList,
        masterFile: url,
        umbrellaFolder: umbrella,
        monitorType: MyActivityMonitor.self
    )!
    await loader.decodeConcurrently(transaction: transaction)

    // Combine all decoded models (master + external references) into one SchemaInstance domain
    let createdModels = await loader.sdaiModels
    let schema = createdModels.first!.underlyingSchema
    let schemaInstance = transaction.createSchemaInstance(
        repository: repository, name: "example", schema: schema)!
    for model in createdModels {
        let _ = await transaction.addSdaiModel(instance: schemaInstance, model: model)
    }

    return await .commit(loader.externalReferences)
}
let externalReferences = disposition.output!
```

### 3. Inspect External Reference Hierarchy & Shape Linkages (`performTransactionRO`)

In a read-only transaction, you can traverse the resolved external reference tree (`level`, `upStream`, `sdaiModels`) and inspect `externalShapeDefinitionLinkages`, which connect `master` assembly definitions to their `detail` component shape representations across separate `.stp` files.

```swift
await session.performTransactionRO { transaction in
    let sortedRefs = externalReferences.values.sorted {
        \$0.level != \$1.level ? \$0.level < \$1.level : \$0.serial < \$1.serial
    }

    for (i, extref) in sortedRefs.enumerated() {
        print("[\(i)] LEVEL.\(extref.level) \(extref.name) (\(extref.status))")
        print("\tUPSTREAM = \(extref.upStream?.name ?? "none")")
        print("\tMODELS   = \(extref.sdaiModels.map { \$0.name })")

        // Inspect cross-file product and shape definition linkages
        for (j, linkage) in extref.externalShapeDefinitionLinkages.enumerated() {
            let product = linkage.master.DEFINITION?.DEFINITION?.FORMATION?.OF_PRODUCT
            let productId   = product?.ID?.asSwiftType ?? "(no product id)"
            let productName = product?.NAME?.asSwiftType ?? "(no product name)"
            let shapeName   = linkage.master.USED_REPRESENTATION?.NAME?.asSwiftType ?? "(no shape name)"

            print("\tLINKAGE<\(j)> ID = '\(productId)' NAME = '\(productName)' / '\(shapeName)'")
            print("\t\tMASTER = \(linkage.master)")
            print("\t\tDETAIL = \(linkage.detail)")
        }
    }
    return .commit(())
}
```

### 4. Validate the Combined Multi-Model Schema Instance (`performTransactionVA`)

A validation transaction (`performTransactionVA`) validates the unified `SchemaInstance` across all loaded models—checking **instance reference domains**, **global rules**, **uniqueness rules**, and **entity `WHERE` rules** concurrently.

```swift
await session.performTransactionVA { transaction in
    let si = repository.contents.findSchemaInstance(named: "example")!
    let schemaInstance = transaction.promoteSchemaInstanceToReadWrite(instance: si)!

    // Run full EXPRESS schema validation asynchronously across all merged models
    let validationPassed = await transaction.validateSchemaInstanceAsync(
        instance: schemaInstance,
        option: .recordFailureOnly,
        monitor: MyValidationMonitor()
    )

    print("Validation passed:", validationPassed)
    print("Domain records:", schemaInstance.instanceReferenceDomainValidationRecord ?? "nil")
    print("Global rules:", schemaInstance.globalRuleValidationRecordDescription)
    print("Uniqueness rules:", schemaInstance.uniquenessRuleValidationRecordDescription)
    print("Where rules:", schemaInstance.whereRuleValidationRecord ?? "nil")
    return .commit(())
}
```

