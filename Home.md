## Unicorn Relies on GraphChi, a Research Vertex-Centric Graph Processing Framework
### We did not want to reinvent the wheel, so we chose GraphChi.

Unicorn uses GraphChi for graph analytics. If you want to understand how GraphChi works, check out this [paper](https://www.usenix.org/system/files/conference/osdi12/osdi12-final-126.pdf).

GraphChi was written in C++, and so we will need to compile it first to run it. Simply,
```
make sdebug
```
Make sure you have `g++-4.9` installed (Take a look [here](https://github.com/crimson-unicorn/core/wiki/Preparation)). We think later versions of `g++` work too, but we can make no guarantees.

We have defined *sketch size* (`-DSKTECH_SIZE`) and *hop count* (`-DK_HOPS`) as compiler macros. We know it is not ideal but we are constrained by GraphChi's framework. If you want to explore those parameters, you will need to recompile the program again.

Once you have compiled the program, you can run each of our experiments using the following commands. Of course, if you decide to run the pipeline one step at a time, your [parsed](https://github.com/crimson-unicorn/parsers/wiki) data may be located in a different path than is defined in our `makefile`. You will have to manually fix it yourself.
- Run `StreamSpot` experiment:`make run_youtube && make run_gmail && make run_vgame && make run_download && make run_cnn && make run_attack`
- Run `Cadets` experiment: `make run_cadets && make run_cadets_attack`
- Run `wget` experiment: `make run_wget && make run_wget_baseline_attack && make run_wget_interval_attack`

There are several tunable parameters when you run GraphChi:
- `decay`: the frequency of weighted exponential decay (`X` number of streamed edges/decay)
- `lambda`: the weight factor (between `0` and `1`)
- `window`: the frequency of new sketches being recorded (`X` number of streamed edges/sketch)
- `interval`: the batch size to stream in new edges (`X` number of streamed edges/batch)
- `chunkify`: whether to chunk the label string (`1`) or not (`0`)
- `chunk_size`: if `chunkify` is set to `1`, we need to set a chunk size