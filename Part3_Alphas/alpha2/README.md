# alpha2

**IT IS CRITICAL THAT YOU RUN `git submodule update --init --recursive` OR UPDATE THE SUBMODULES BEFORE ACCESSING THIS ALPHA.** The core for this project is hosted on one of our own websites (GitHub file size limits prohibited us from hosting directly withing the repo). If all else fails the code is viewable at https://cmcgann.com/git/?p=ece284_final_synth.git;a=tree;h=refs/heads/main;hb=refs/heads/main

- **Idea**: We synthesized our multiplier and full design in the SKY130 PDK. We analyzed the results in our report.
- **Type**: hardware.
- **Files**: Everything is in `synth`. Outputted `gds` files (silicon images) can be found in `results/<design>/final/gds/*`. The rest of the outputs are located in the design folder. The OpenLANE (open source synthesis tool) configurations can be found in `openlane`.
- **How to run**: There isn't necessarily a way to run this. If you are interested you can poke around in our design output folder and open the `gds` file with a program like `klayout`.
- **Result**: Our report details the full results. You can explore our power/area data in the `results` folder.
