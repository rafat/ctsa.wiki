# AUTO ARIMA Class and Functions

```
auto_arima_object auto_arima_init(int *pdqmax,int *PDQmax,int s, int r, int N);

pdqmax - Integer array of [pmax,dmax,qmax] where,
    pmax is the maximum number of AR coefficients in the search grid
    qmax is the maximum number of MA coefficients
    dmax is the maximum number of times the series needs to be differenced

Set pdqmax to NULL if you want to use the default [5,2,5] values

PDQmax - Integer array of [Pmax,Dmax,Qmax] where,
    Pmax is the maximum number of Seasonal AR coefficients in the search grid
    Qmax is the maximum number of Seasonal MA coefficients
    Dmax is the maximum number of times the series needs to be differenced (s*D)


Set PDQmax to NULL if you want to use the default [2,1,2] values

N - Length of Time Series
s - Seasonality/Period
r - Number of exogenous variables


```