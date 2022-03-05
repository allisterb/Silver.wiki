# About
This page documents how smart contract CIL code is validated by the Stratis CLR VM and by the SCT tool before it is uploaded and run. The intention is to port this validation in its entirety to the Silver Roslyn diagnostic analyzer.

# Smart contract validation
Smart contract validation in Stratis is implemented in two parts -- a validator that defines what properties of CIL code in a bytecode assembly will be checked, and a policy that defines what properties are valid.
The Stratis [smart contract validator](https://github.com/stratisproject/StratisFullNode/blob/master/src/Stratis.SmartContracts.CLR.Validation/SmartContractValidator.cs) contains two main categories of validators: 
* [Format validators](https://github.com/stratisproject/StratisFullNode/blob/master/src/Stratis.SmartContracts.CLR.Validation/FormatPolicy.cs)
* Determinism validators
 
# Format validators
Format validators and policies analyze how CIL code in a smart contract is defined and organized, what types can be used and referenced, and what C# syntax is allowed.
````csharp
public static ValidationPolicy Default = new ValidationPolicy()
            .ModuleDefValidator(new AssemblyReferenceValidator(AllowedAssemblies))
            .ModuleDefValidator(new ModuleReferenceValidator())
            .ModuleDefValidator(new ContractToDeployValidator())
            .TypeDefValidator(new NamespaceValidator())
            .TypeDefValidator(new StaticConstructorValidator(), t => t.IsContractType())
            .TypeDefValidator(new GenericTypeValidator(), t => t.IsContractType())
            .TypeDefValidator(new SingleConstructorValidator(), t => t.IsContractType())
            .TypeDefValidator(new ConstructorParamValidator(), t => t.IsContractType())
            .TypeDefValidator(new InheritsSmartContractValidator(), t => t.IsContractType())
            .TypeDefValidator(new FieldDefinitionValidator(), t => t.IsContractType())
            .NestedTypeDefValidator(new TypeHasMethodsValidator())
            .NestedTypeDefValidator(new TypeHasNestedTypesValidator())
            .NestedTypeDefValidator(new NestedTypeIsValueTypeValidator())
            .MethodDefValidator(new TryCatchValidator())
            .MethodDefValidator(new MethodParamValidator())
            .MethodDefValidator(new GenericMethodValidator())
            .MethodDefValidator(new PInvokeValidator())
            .InstructionValidator(new MultiDimensionalArrayValidator())
            .InstructionValidator(new NewObjValidator());
````
## Assembly Reference Validation
````csharp
 public static HashSet<Assembly> AllowedAssemblies = new HashSet<Assembly> {
            Runtime,
            Core,
            typeof(SmartContract).Assembly,
            typeof(Enumerable).Assembly,
            typeof(IStandardToken).Assembly
        };
