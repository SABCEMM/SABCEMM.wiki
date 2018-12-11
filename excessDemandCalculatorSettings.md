## `<excessDemandCalculatorSettings>`

Either `ExcessDemandCalculatorLLS` for LLS model or else `ExcessDemandCalculatorHarras` or `ExcessDemandCalculatorFW` for the FW model.

| element | type |
| --- | --- |
| excessDemandCalculatorClass | string

For the `ExcessDemandCalculatorLLS` also a `<mode>` can be specified:

| element | type | value
| --- | --- | --- |
| mode | string | any of: `original`, `substractinterest`, `relaxexp`, `substractlasted`, `substractexpectedvolume` |

### Example

```
<excessDemandCalculatorSettings>
    <excessDemandCalculatorClass>ExcessDemandCalculatorLLS</excessDemandCalculatorClass>
    <mode>original</mode>
</excessDemandCalculatorSettings>
```
