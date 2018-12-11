Note that, although all agents are optional, this block **must not be empty**, i.e you must specify at least one valid element. If only one (unique) AgentClass is of need they can be specified as 

```
...
<agents>
    <AgentX>
    <AgentX/>
    <AgentY>
    <AgentY/>
<agents/>
...
```

In case a simulation with the same agent type with different parameters should be done, you have to ensure unique naming and set a type: (TODO: I think that is not universally true anymore.

```
...
<agents>
    <a1>
        <type>AgentX</type>
        ...
    <a1/>
    <a2>
        <type>AgentX</type>
        ...
    <a2/>
<agents/>
...
```

Possible agent types are

| element | type | optional 
| --- | --- | --- |
| AgentHarras | block | yes
| AgentCross | block | yes
| AgentEMB | block | yes
| AgentRII | block | yes
| AgentFW | block | yes
| AgentLLS | block | yes

**For all agent groups the following parameters are required:**


| element | type | optional
| --- | --- | --- |
| count | int | no, except for AgentLLS. Value is ignored for AgentFW.
| cash | float | no, except for AgentFW.
| stock | float | no, except for AgentFW.
| Group | block | yes. Must not be specified for AgentLLS or AgentFW.

## `<AgentHarras>`

| element | type |
| --- | --- |
| C1 | float |
| C2 | float |
| C3 | float |
| threshold | float
| g | float
| alpha | float
| neighbourhoodGeneratorClass | "LatticeNeighbourhoodGenerator"


## `<AgentCross>`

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

## `<AgentLLS>`

| element | type | optional |
| --- | --- | ---
| riskTolerance | float | no (maybe this parameter can be made optional)
| stdNoiseSigma | float | no
| initialGamma | float | no
| switchable | bool | yes (default=false)

In the LLS model, agents can pursue one out of two investment strategies. That is also reflected in their input parameters.  In an `AgentLLS` block, *at least one* of the following blocks must be specified, in addition to the parameters above:

### `<AgentEMB>`

| element | type | optional
| --- | --- | ---
| count | int | no
| group | Group | yes
| utility | one of ('original', 'book')
| historyMean | float | no
| historySigma | float | no
| initialGamma | float | no
| gammaMin | float | yes (default=0.01)
| gammaMax | float | yes (default=0.99)
| memorySpan | float | must be omitted if memorySpanMu and memorySpanSigma are specified.
| memorySpanMu | float | must be omitted if memorySpan is specified.
| memorySpanSigma | float | must be omitted if memorySpan is specified.

`historyMean` and `historySigma` define how the memory of length `memorySpan` is initialized.

### `<AgentRII>`
 
| element | type |
| --- | ---
| count | int
| utility | one of ('original', 'logarithmic')
| k | float

## `<AgentFW>`

| element | type | optional |
| --- | --- | ---
| count | int | no (but its value is ignored)
| switchingStrategy | one of ('DCA', 'TPA', 'TPAC', 'TPACI') | no
| indexStrategy | any string from the letters 'WHPM', without repeating letters | no
| alpha_w | float | no if 'W' is an index strategy, must not be specified otherwise.
| eta | float |  no if 'W' is an index strategy, must not be specified otherwise.
| alpha_0 | float | no if 'P' is an index strategy, must not be specified otherwise.
| alpha_n | float | no if 'H' is an index strategy, must not be specified otherwise.
| alpha_p | float | no if 'M' is an index strategy, must not be specified otherwise.

In the FW model, agents can pursue one out of two investment strategies. That is also reflected in their input parameters. In an `AgentFW` block, *both* of the following blocks must be specified, in addition to the parameters above.

### `<AgentChartist>`

| element | type | optional
| --- | --- | ---
| phi | float | no
| sigma | float | no
| fundamentalPrice | float | no

See also the C++ class `AgentFWChartist`.

### `<AgentFundamentalist>`

| element | type | optional
| --- | --- | ---
| chi | float | no
| sigma | float | no

See also the C++ class `AgentFWFundamentalist`.

## `<Group>`

Can contain multiple instances of g, if the agent is part of multiple groups.

| element | type |
| --- | ---
| g | int

Example:

```
<Group>
     <g>1</g>
     <g>2</g>
     <g>3</g>
 </Group>
```

```
<Group>
     <g>7</g>
 </Group>
```
