# Ved Panse

What amazes me about computers is how much they can do when you change the way you represent a problem. Sometimes the most interesting optimization isn't a faster algorithm, but figuring out how to avoid doing most of the work in the first place.

While working on Falcon Eye, I had to deal with over 40 GB of terrain data on an STM32H745 microcontroller. The display needed to run at 30 FPS, entirely offline. Since only a small part of the terrain was visible at any given time, the problem became one of spatial indexing, compression, selective decompression and memory management. I spent months experimenting with how to store terrain tiles in flash and decompress them in parallel.

My time working on the iOS keyboard at Apple got me thinking about a different kind of constraint: **when does a computation stop being useful?** In a system that responds to a person in real time, finishing a task isn't necessarily the right thing to do. Sometimes the context has already changed, and the best thing a scheduler can do is cancel the task.

I've been exploring the layer between mathematical operations and the hardware that executes them. Take matrix multiplication. The mathematics doesn't change between an Arm CPU and an NVIDIA GPU, but the useful memory layouts, tile sizes, and costs of moving data do. I'm interested in how a runtime can account for those differences without requiring the programmer to write a completely separate implementation for every device.

I'm also interested in what happens when a computation spans multiple machines. With ShardWise, I'm experimenting with dependency graphs and scheduling in Rust, with the goal of recovering partially completed computations after machine failures. I have the dependency scheduler implemented; the replication and recovery mechanisms are still a work in progress.

Outside of systems, I really enjoy mathematics, competitive programming and numerical linear algebra. I like problems where the hard part is finding a better way to look at them.
