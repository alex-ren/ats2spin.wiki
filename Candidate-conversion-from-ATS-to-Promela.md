The files in the fold `scratch/conversion` are for demonstrating how models can be constructed in ATS and what the generated Promela models look like.

* [`Promela.sats`](https://github.com/alex-ren/ats2spin/blob/master/scratch/conversion/Promela.sats)

This files contains declaration of primitives in ATS, which can be used in constructing models.

* `DP.dats`, `DP_dats.pml`

`DP.dats` contains a proposed model in ATS of the well-known dining philosopher problem. `DP_dats.pml` is the corresponding model in Promela. Currently the content of `DP_dats.pml` is written manually. But in the future, most of the content should be generated from `DP.dats` via a tool. And only a small portion it is supposed to be manually constructed in Promela to facilitate the model directly constructed in ATS.

To use SPIN to do a random simulation of the model, simply execute the following:
```shell
>> spin DP_dats.pml
```

To use SPIN to do a verification, please execute the following commands:
```shell
>> spin -a DP_dats.pml
>> gcc -o pan pan.c
>> ./pan
>> spin -t DP_dats.pml
```
You can see from the output that 5 processes (philosophers) all block at the same line of code.

Another way to do verification, which is relatively easier, is to use the GUI-based tool for SPIN, called iSpin. Open `DP_dats.pml` with iSpin, in the tab of `Verification`, click `Run`. You can see the output of the verification process in the pan in the lower right corner of the window. Switch to the tab `Simulate/Replay`, click `(Re)Run`, then you can see the trace leading to the expected deadlock.

* `Peterson.dats`, `Peterson_dats.pml`

`Peterson.dats` contains a proposed model in ATS of the well-known solution for mutual exclusion problem, peterson's algorithm. `Peterson_dats.pml` is the corresponding model in Promela.

* `prime_chan.pml`

`prime_chan.pml` contains a model for the sieve algorithm for generating prime numbers. The original ATS code is from https://github.com/steinwaywhw/nepls-15-demo/blob/master/simplesession.dats, which is for demonstrating the application of session types in ATS. It's difficult to translate the code to Promela in a straight forward way. Thus I wrote `prime_chan.pml`. I am working on a model in ATS which can be translated to `prime_chan.pml` in an automatic way.