Current aim of this fork is to create a support for .mlb files - MosMLB tool, see src/mosmlb/README.md. Current branch is mosmlb-stage2, as we are at stage 2.

Finally I would like to be able to compile MLton with MoscowML. This would make bootstrapping of MLton much easier, since MoscowML depends only on C compiler (for bytecode virtual machine camlrunm - src/runtime).