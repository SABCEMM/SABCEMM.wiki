Input files use the [XML](https://de.wikipedia.org/wiki/Extensible_Markup_Language)-format.
For a first trial you can use the predefined input files from https://github.com/SABCEMM/SABCEMM/tree/master/input. You can also write your own input files.

If not specified otherwise, a parameter is not optional and must be specified.

## `<settings>`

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

In a `<settings>` section the following parameters can be specified

| element | type | optional
| --- | --- | --- |
| writer | string | yes, default: WriterTxt
| filename | string | yes, default 'output'
| numthreads | int | yes, default: 1; Amount of Threads to use if OMP is enabled.
| simulationsPerFile | int | yes, default: 1; Splits the simulations results into multiple outputfiles

## `<case>`

In each `<case>`-element, parameters for one run of the simulation are given. All elements inside `<case>` are written into the output. Additional identifier for a simulation can be added here. 

Most of the settings are stored here as XML-elements:

| element | type | optional
| --- | --- | --- |
| numsteps | int | no
| outputname | string | no
| deltaT | float | no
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

Some settings are logically dependent and therefore encapsulated in higher XML-elements.

## Blocks

The following elements must be specified in an enclosing `<case>`-element.

* [agents](../agents)
* [RNGSettings](../RNGSettings)
* [excessDemandCalculatorSettings](../excessDemandCalculatorSettings)
* [priceCalculatorSettings](../priceCalculatorSettings)
* [dividendSettings](../dividendSettings)
* [QoI](../QoI)

## `<include>`
**Experimental!**

An `<include>`-element can be used on the settings level to include entire `<case>`-sections from a different file.

The text in an `<include>`-element is used a file path. The file path is relative to SABCEMM's current working directory, so you are advised to use an absolute path for now. The current approach suffers from ambuigity regarding agents. It is unclear whether two `<Agent>`-elements belong together or describe different agent groups. We intend to solve this using IDs for Agent sections. For now, we assume that each two `<Agent>`-elements describe distinct agents, if no IDs are specified at all or if their IDs dont match. To be extra clear, those IDs will only be used to get the correlation right during parsing, they will not be visible after initialization.