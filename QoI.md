## `<qoi>`

Quantities of Interest (qoi) are computed from raw simulation results and are required to save the simulations results to disk.
QoI can be computed from the following raw timeseries:

* cash
* stock
* embGamma
* excessDemand
* fwSharesChartist
* fwSharesFundamentalist
* harrasK
* price
* switchableShares
* wealth
* return
* logReturn
* absReturn
* absLogReturn

The methods for computation are:

| method |  |
| ------ | ------ |
|full | Write full timeseries to disk. |
|mean | Computes the mean value. |
|variance | Computes the variance. |
|kurtosis | Computes the kurtosis. |
|excessKurtosis | Computes the normalized/excess kurtosis. |
|moment | Computes the n-th Moment. |
|skew | Computes the skew. |
|minimum | Finds the minimum. |
|maximum | Finds the maximum. |
|quantile | Computes the 0.001,0.01,0.1,0.25,0.5,0.75,0.9,0.99,0.999 quantiles. |
|hill | Computes the n% hill estimator. |
|autocorrelation | Computes the autocorrelation at time step k. |

**Example**

```
<qoi>
            <return>
                <full />
                <mean />
                <variance />
            </return>
            <excessdemand>
                <kurtosis />
                <excesskurtosis />
                <moment>4</moment>
            </excessdemand>
            <price>
                <quantile />
                <hill>0.1</hill>
                <autocorrelation>60</autocorrelation>
            </price>
            <absreturn>
                <full />
                <excesskurtosis />
                <moment>
                    <m1>2</m1>
                    <m2>5</m2>
                </moment>
                <hill>0.5</hill>
                <autocorrelation>6</autocorrelation>
            </absreturn>
            <logreturn>
                <full />
                <mean />
                <variance />
            </logreturn>
            <abslogreturn>
                <moment>4</moment>
                <hill>
                    <h1>0.1</h1>
                    <h2>0.05</h2>
                    <h3>0.01</h3>
                </hill>
                <skew />
                <autocorrelation>
                    <a1>10</a1>
                    <a2>20</a2>
                    <a3>30</a3>
                </autocorrelation>
            </abslogreturn>
</qoi>
```
