There are various small details that can slip the mind when modeling with vis_sample, so here's a rudimentary checklist: 

1. Check that the visibility weights are correct! (See [https://casaguides.nrao.edu/index.php/DataWeightsAndCombination](https://casaguides.nrao.edu/index.php/DataWeightsAndCombination))

2. If you want to average channels before modeling, be sure to use either split or mstransform. While cvel can bin channels, it is not recommended by the ALMA Knowledgebase at this time (see [https://help.almascience.org/index.php?/Knowledgebase/Article/View/172/5/why-are-data-binned-averaged-by-task-cvel-so-noisy](https://help.almascience.org/index.php?/Knowledgebase/Article/View/172/5/why-are-data-binned-averaged-by-task-cvel-so-noisy)). When you split, you'll probably want to set keepflags=False to drop all flagged rows, since presumably you don't need that information for modeling. 

3. Since ALMA doesn't Doppler track, you'll want to use the cvel task on your data. If you have data observed on different days, watch out for [this](http://keflavich.github.io/blog/cvel-errors.html) problem! 

4. vis_sample by default will interpolate onto ALL uv points you feed it, regardless of whether it originates from flagged data. To perform a chi^2 calculation, you will need to make sure that you exclude flagged data and the corresponding points in the interpolated model array returned by vis_sample. (see import_data_ms in file_handling.py for an example of how to pull out information about flags from a measurement set). 

(We could/should probably add a script with helper functions that's separate from the main vis_sample workflow, if it makes things easier for people)