## `<RNGSettings>`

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
