Blue noise sampling: Create n dimensional blue noise evenly sampling parameter space. Run strategy for each point. One can compare classes of strategy by comparing the sharpe ratio statistics on the distribution.

By adding another variable (dimension) we can see which is the most promising direction to enhance a trading algorithm.

Can be used in an arbitrary number of dimensions.

High dimensions Can be used to determine the efficacy of exotic indicators (for example CONV). one could compare 1x 6 length CONV vs. 2x 3 length CONVs, with results ANDed together.

CONV could work on candlestick high low close variables, or output of other indicators- e.g. SMA, or STOCH.

Is CONV equivalent to a>b>c i.e. SMA triple condition? No. Can only synthesise a>b. 

CONV is an inner product. For a>b>c we need two dot products. Both of which have to be above 0 (epsilon).

First CONV 1,-1,0
Second CONV 0,1,-1

Both positive implies a>b>c

To use dual conv on SMA needs 10 dimensions. 3 SMA periods, 2x3 CONV,  1 epsilon.

Could try using DE first, to see if anything turns up. IF so, use blue noise in 10 dimensions - will need high sample count.

We could use dual CONV on raw data



Indicators:

SMA cross

SMA triple cross

STOCH triple cross


