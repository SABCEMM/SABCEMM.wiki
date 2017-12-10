Input files use the [XML](https://de.wikipedia.org/wiki/Extensible_Markup_Language)-format.
For a first trial you can use the predefined input files found in the repository. You can also write your own input files.

Pitfalls
=

The program is **case-sensitive** to the names of XML-elements *and* their values.


Structure
=

The input-file is organized hierarchically.  A `<settings>`-element must enclose the whole file.

In the `<settings>`-element, one or more `<case>`-elements can be specified. You must specify at least one  `<case>`.
Your input will have the following structure:
```
<settings>
  <case>
    <!-- settings for case 1 -->
    ...
  </case>
  <case>
    <!-- settings for case 2 -->
    ...
</settings>
```

If not specified otherwise, a parameter is not optional and must be specified.

`<case>`
=

In each `<case>`-element, parameters for one run of the simulation are given. 

Most of the settings are stored here as XML-elements:

| element | type | optional
| --- | --- | --- |
| numsteps | int | no
| outputname | string | no
| deltaT | float | no
| writerClass | string | no
| startPrice | float | no
| repetitions | int | yes

Specify the setting in question as an XML-element that contains the value.

For example, if you want the simulation to run 30 steps, write:
```
<numsteps>
  30
</numsteps>
```
Or, in a more compact form: `<numsteps>30</numsteps>`

Some settings are logically dependent and therefore encapsulated in higher XML-elements. For those settings, see blocks.

Blocks
=

The following elements must be specified in an enclosing `<case>`-element.

`<RNGSettings>`
-
SABCEMM supports multiple random number generators:
*  **RandomGeneratorStdLib** : The RNG from the C++ standard library.
*  **RandomGeneratorIntelMKL** : The RNG from the [Intel Math Kernel Library](https://software.intel.com/en-us/mkl). It has to be provided by the user during the compiling procedure.
*  **RandomGeneratorNAG** : The RNG from the [NAG Library](https://www.nag.co.uk/nag-c-library). It has to be provided by the user during the compiling procedure.
*  **RandomGeneratorStdLibOld** : The old RNG from C99 standard.
*  **RandomGeneratorRANDU** : An explicitly bad RNG implimented according to [this](https://en.wikipedia.org/wiki/RANDU)
*  **RandomGeneratorFromFile** : Reads pregenerated random numbers from a file.

| element | type | optional
| --- | --- | --- |
| RNG | string | no
| seed | int | yes
| poolSize | int/block | yes
| fileName | string | required for RandomGeneratorFromFile

`<poolSize>` can be an int, e.g. `<poolSize>100</poolSize>` to generate uniform and normal random pools of the same size. `<poolSize>` can be a block of the form

```
<poolSize>
    <normal>688</normal>
    <uniform>445</uniform>
</poolSize>
```
to generate pools of different sizes.

`<agents>`
-
Note that, although all agents are optional, this block **must not be empty**, i.e you must specify at least one valid element.

| element | type | optional 
| --- | --- | --- |
| AgentHarras | block | yes
| AgentCross | block | yes
| AgentEMB | block | yes
| AgentRII | block | yes

**For all agent groups the following parameters are required:**


| element | type | optional
| --- | --- | --- |
| count | int | no
| cash | float | no
| stock | float | no
| Group | block | yes

`<AgentHarras>`
-
| element | type |
| --- | --- |
| C1 | float |
| C2 | float |
| C3 | float |
| threshold | float
| g | float
| alpha | float
| neighbourhoodGeneratorClass | "LatticeNeighbourhoodGenerator"


`<AgentCross>`
- 
| element | type |
| --- | ---
| A1 | float
| A2 | float
| b1 | float
| b2 | float

For `<AgentCrossWealth>` also the investment ratio:

| element | type |
| --- | ---
| gamma | float

`<AgentEMB>`
- 
| element | type |
| --- | ---
| stdNoiseSigma | float
| riskTolerance | float
| memorySpan | int
| historyMean | float
| historySigma | float
| initialGamma | float

`historyMean` and `historySigma` define how the memory of length `memorySpan` is initialized.

`<AgentRII>`
- 
| element | type |
| --- | ---
| stdNoiseSigma | float
| riskTolerance | float
| k | float

`<Group>`
- 
Can contain multiple instances of g, if the agent is part of multiple groups.

| element | type |
| --- | ---
| g | int

Example:

`<Group>
     <g>1</g>
     <g>2</g>
     <g>3</g>
 </Group>`

`<Group>
     <g>7</g>
 </Group>`

`<dataItemCollectorClasses>`
-
This element may contain one or more of the following elements: `<DataCollectorPrice>, <DataCollectorExcessDemand>, <DataCollectorHarrasK>, <DataCollectorAmountOfCash>, <DataCollectorAmountOfStock>, <DataCollectorWealth>, <DataCollectorEMBGamma>`.

Certain *DataItemCollectors* can track only a certain group of agents. The `<groupToTrack>` has to match one of the groups assigned to an agent to get tracked. If this parameter is missing all agents are tracked.

All those elements are structurally identical:

`<dataCollector*>`
-
| element | type | optional
| --- | --- | ---
| writeInterval | int | yes (default = 0)
| collectInterval | int | yes (default = 1)
| groupToTrack | int | yes
| name | string | yes
| method | string | yes

For `<DataCollectorHarrasK>, <DataCollectorAmountOfCash>, <DataCollectorAmountOfStock>, <DataCollectorWealth>` the `method` determines how the values of the agents are treated (for the others there is no effect):

| method | explanation
| --- | --- | ---
| mean | Computes the average value over all agents in the group.
| std | Computes the standard deviation of the value.
| detail | Saves the value for every agent, i.e. everytime a whole vector is saved not just a value. ATTENTION: Can generate GIGANTIC files.

 
example:
```
<dataItemCollectorClasses>
   <DataCollectorPrice>
        <collectInterval>4</collectInterval>
    </DataCollectorPrice>
    <DataCollectorExcessDemand>
        <writeInterval>5</writeInterval>
        <collectInterval>3</collectInterval>
    </DataCollectorExcessDemand>
    <DataCollectorHarrasK />
    <DataCollectorAmountOfCash />
    <DataCollectorAmountOfStock>
        <writeInterval>2</writeInterval>
        <groupToTrack>3</groupToTrack>
        <method>detail</method>
     </DataCollectorAmountOfStock>
     <DataCollectorWealth />
</dataItemCollectorClasses>
```

`<excessDemandCalculatorSettings>`
-
Either `ExcessDemandCalculatorLLS` for LLS model or else `ExcessDemandCalculatorHarras`.

| element | type |
| --- | --- |
| excessDemandCalculatorClass | string


`<priceCalculatorSettings>`
-
| element | type | required
| --- | --- | --- |
| priceCalculatorClass | one of ("PriceCalculatorHarras", "PriceCalculatorGeneral", "PriceCalculatorBisection", "PriceCalculatorCross", , "PriceCalculatorLLS")
| fFunction | block | PriceCalculatorGeneral
| gFunction | block | PriceCalculatorGeneral
| marketDepth | float | PriceCalculatorHarras and PriceCalculatorGeneral
| epsilon | float | PriceCalculatorBisection
| maxIterations | int | PriceCalculatorBisection
| lowerBound | float | PriceCalculatorBisection
| upperBound | float | PriceCalculatorBisection
| theta | float | PriceCalculatorCross

`<fFunction>`
-
| element | type | optional
| --- | --- | --- |
| kind | one of ("FConstant", "FLinear", "FHarras") | no
| constant | float | mandatory if kind == "FConstant"  or kind == "FLinear", ignored otherwise.

`<gFunction>`
-
| element | type | optional
| --- | --- | --- |
| kind | one of ("GConstant", "GLinear") | no
| constant | float | no

`<dividendSettings>`
-

Required for LLS-Agents

| element | type
| --- | --- |
| Z1 | float
| Z2 | float
| interestRate | float
| initialDividend | float