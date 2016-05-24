# Plugin development

If you want to implement a plugin, read the instructions carefully and follow them step by step:

1. Create a new Maven module for a group of plugins. Its parent should be `kimage.plugins` module.
2. For each plugin create a new class that extends `pl.edu.uj.kimage.plugin.FlowStep`. It should contain an algorithm specific for the plugin and publish its results by calling method `publish`. Example: `pl.edu.uj.kimage.plugins.lookup.table.InvertFlowStep`.
3. For each plugin create a new class that implements `pl.edu.uj.kimage.plugin.FlowStepFactory` interface. Example: `pl.edu.uj.kimage.plugins.lookup.table.invert.InvertStepFactory`.
4. For each plugin create a new class that implements an interface `pl.edu.uj.kimage.plugin.Plugin`. Example: `pl.edu.uj.kimage.plugins.lookup.table.invert.InvertPlugin`.
5. Create unit test proves that the algorithm is correct.