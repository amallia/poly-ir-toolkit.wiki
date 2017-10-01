<h1>Introduction</h1>

<p>This document will explain the system requirements necessary for the Poly IR Toolkit (referred to as PolyIRTK from here on), as well as how to compile it, and it's various usage modes.</p>

<h1>System Requirements</h1>

<p>PolyIRTK has been developed with and tested on recent Linux distributions; however, it should run on POSIX compliant operating systems (but perhaps with some tweaks).</p>

<h1>Compiling</h1>

<p>PolyIRTK uses standard C++ as much as possible. It's been compiled with GCC 4.x (recent versions should work OK). It's possible there is some GCC specific code (but not much). It comes with a Makefile, so as long as the following libraries are installed in their default locations, it should compile without changes.</p>

<p><strong>Dependent Libraries:</strong>
  * zlib
  * POSIX Threads
  * POSIX Asynchronous I/O (AIO)</p>

<p>The Threads and AIO libraries should come with any POSIX compliant OS. zlib has been ported to just about every OS in existence.</p>

<h1>Code Style</h1>

<p>If you would like to hack on PolyIRTK, you'll find that the code style closely follows that of the <a href="http://google-styleguide.googlecode.com/svn/trunk/cppguide.xml">Google C++ Style Guide</a>. I felt it was very practical and easy to follow.
The main deviation is in the maximum horizontal line size; instead of 80 characters, PolyIRTK uses 160 characters, which I feel takes better advantage of high resolution widescreen monitors.</p>

<h1>Configuration</h1>

<p>PolyIRTK comes with a sample configuration file, 'irtk.conf'. There are many powerful options, which are described in the sample configuration file. Some of the things that can be done through the configuration file (this is, by far, not a complete list):
  * Tune memory usage for the various modes.
  * Define the index coding policies for docIDs, frequencies, positions, and block headers. There are separate coding policies for the indexing and merging steps, allowing you to generate an index with one set of coding policies, and then re-merge with a different set of coding policies.
  * Control whether the index will be indexed/merged with positions (word level index).
  * Control whether the index will remain cached on disk, or loaded fully into main memory.</p>

<h1>Command Line Usage</h1>

<p>PolyIRTK tries to play nice with other UNIX tools; many of the options allow input to come from stdin so that they could be used with pipes and I/O redirection.
Below are some examples of the most common usage modes.</p>

<h2>Indexing</h2>

<p><strong><code>irtk --index &lt; input</code></strong></p>

<p>The indexer reads the paths to the files it should index from stdin; the above command redirects the standard input to come from a file called 'input'.
The input file is a plain text file that should contain the absolute paths (or relative to the current directory) to the files you need to index, one per line.
PolyIRTK can index either TREC (i.e. Gov2 dataset) or WARC (i.e. ClueWeb dataset) formatted files; however, they must be gzipped. The type of input file is specified in the configuration file.</p>

<h2>Merging</h2>

<p><strong><code>irtk --merge</code></strong></p>

<p>This command will merge all the index slices from the initial indexing step (with extensions 0.y) into one index, consisting of the files 'index.idx', 'index.lex', 'index.dmap_basic', 'index.dmap_extended', and 'index.meta'. Depending on the configuration file, intermediate slices may also be left intact (otherwise, they will be deleted).</p>

<p><strong><code>irtk --merge-input</code></strong></p>

<p>In this command, the merger will read from stdin those files you want to merge followed by the new index slice name. You can specify new groups of files to be merged by leaving an empty new line after the new index slice name.</p>

<h3>Additional Options</h3>

<p><strong><code>--merge-degree=[value]</code></strong></p>

<p>Specify the merge degree to use (default is 64).</p>

<h2>Querying</h2>

<p><strong><code>irtk --query [IndexName]</code></strong></p>

<p>Queries the index slice named by 'IndexName'. 'IndexName' can be either of the form 'index_name' if it's a fully merged index, or 'index_name:0.1' if it's an index slice that hasn't been fully merged.  In both cases, the document map files 'index.dmap_basic' and 'index.dmap_extended' will be used, since the document map is shared across all indices.
If the 'IndexName' is left out, the default is to use the index with the files 'index.idx', 'index.lex', 'index.dmap_basic', 'index.dmap_extended', and 'index.meta'.</p>

<h3>Additional Options</h3>

<p><strong><code>--query-mode=[value]</code></strong></p>

<p>Sets the querying mode. Value is one of 'interactive', 'interactive-single', 'batch', or 'batch-bench'; default is 'interactive'.</p>

<p><strong>'interactive'</strong>: Will read queries from stdin, displaying a search prompt. User cleanly ends querying with 'Ctrl-D'.</p>

<p><strong>'interactive-single'</strong>: Will read a single query from stdin, displaying a search prompt, and will exit cleanly after running the single query.</p>

<p><strong>'batch'</strong>: Will read all queries from stdin and save them in memory. All queries will be timed and query statistics collected; their results will be displayed unless the '--result-format' option is set to 'discard' (the queries themselves will be displayed regardless). This should not be used for benchmarking because the caches are not warmed up.</p>

<p><strong>'batch-bench'</strong>: Will read all queries from stdin and save them in memory. First, the query log will be executed without timing the queries; then it will be executed a second time, with all queries timed and query statistics collected. Useful when benchmarking with memory mapping the index or using the LRU cache.</p>

<hr>

<p><strong><code>--result-format=[value]</code></strong></p>

<p>Sets the format of the result output. Value is one of 'trec', 'normal', 'compare', and 'discard'; default is 'normal'.</p>

<p><strong>'trec'</strong>: Will output results in a format suitable for running the 'trec_eval' program on the output. Document URLs will be replaced with document TREC identifiers.</p>

<p><strong>'normal'</strong>: Will output the docIDs, scores, and document URLs.</p>

<p><strong>'compare'</strong>: Will output the docIDs and scores in a compact format. The query will also be output before the results start. Useful for comparing results for different query algorithms.</p>

<p><strong>'discard'</strong>: Will discard all output. Useful for running large batch queries during benchmarking.</p>

<hr>

<p><strong><code>--query-algorithm=[value]</code></strong></p>

<p>Sets the query algorithm to use. Value is one of 'default', 'daat-and', 'daat-or', 'dual-layered-overlapping-daat', 'dual-layered-overlapping-merge-daat', 'layered-taat-or-early-terminated', 'wand', 'max-score', 'daat-and-top-positions'; 'default' chooses a reasonable algorithm based on the index type (whether it's layered, in-memory, etc.).</p>

<hr>

<p><strong><code>--query-stop-list-file=[value]</code></strong></p>

<p>Provide a stop list of terms that we'll be ignoring while executing queries. We will remove these terms from queries. Value is the path to the stop list file (one term per line).</p>

<hr>

<p><strong><code>--memory-map-index</code></strong></p>

<p>Memory maps the index; this does not load the pages into memory beforehand. The index will be loaded as we execute the queries and request blocks. During the 'batch-bench' query mode, we execute all queries twice to make sure they get loaded into memory before we time the query run time.</p>

<h2>Debug and Performance</h2>

<p><strong><code>irtk --cat [IndexName]</code></strong></p>

<p>Outputs the specified index in a human readable format.</p>

<h3>Additional Options</h3>

<p><strong><code>--cat-term=[term]</code></strong></p>

<p>Only output the list for the specified term.</p>

<hr>

<p><strong><code>irtk --diff [IndexName1] [IndexName2]</code></strong></p>

<p>Output the differences between two indices in a human readable format.</p>

<h3>Additional Options</h3>

<p><strong><code>--diff-term=[term]</code></strong>
Only output the differences in the lists for the specified term.</p>

<hr>

<p><strong><code>irtk --test-compression</code></strong></p>

<p>Run compression and decompression tests.</p>

<hr>

<p><strong><code>irtk --test-coder=[coder]</code></strong></p>

<p>Test a particular coder. Coder is one of 'rice', 'turbo-rice', 'pfor', 's9', 's16', 'vbyte', or 'null'.</p>

<hr>

<p><strong><code>--loop-over-index-data=[term]</code></strong></p>

<p>Loops over an inverted list (decompresses but does not do any top-k). Useful for benchmarking decompression coders.</p>

<hr>

<p><strong><code>--retrieve-index-data=[term]</code></strong></p>

<p>Retrieves index data for an inverted list into an in-memory array. See function 'RetrieveIndexData()' in 'ir_toolkit.cc'.</p>

<h2>Remapping</h2>

<p>First, generate the remapping file. Currently, PolyIRTK only supports reordering docIDs by their URLs.</p>

<p><strong><code>irtk --generate-url-sorted-doc-mapping=url_sorted_doc_id_mapping &lt; input</code></strong></p>

<p>Note that it's important that the input files are the same ones, and appear in the same order, as those used to generate the index that's going to be remapped. This is because the docIDs are assigned sequentially during the indexing process, and me must remap based on these same sequentially assigned docIDs.
The output of the above command will produce a file named 'url_sorted_doc_id_mapping'.</p>

<p>This file can be used as an input to the actual docID reordering procedure.</p>

<p><strong><code>irtk --remap=url_sorted_doc_id_mapping</code></strong></p>

<p>The output of the remapping procedure will be a new index with the prefix 'index_remapped'.</p>

<p>To query, you must specify the name of the remapped index to use, like so:</p>

<p><strong><code>irtk --query index_remapped</code></strong></p>

<p>During querying, the document map will load the mapping file, in order to properly be able to translate the document lengths and URLs.
Note that for querying, currently, the mapping file must be named 'url_sorted_doc_id_mapping'.</p>

<h2>Layering</h2>

<p><strong><code>irtk --layerify</code> <code>[</code>InputIndexName<code>]</code> <code>[</code>OutputIndexName<code>]</code></strong></p>

<p>This will use 'index' to generate a new layered index named 'index_layered', by default. You can override these defaults by specifying InputIndexName and OutputIndexName, respectively.</p>

<p>You will want to specify some layering options in the configuration file; alternatively, you can specify them on the command line, like so:</p>

<p><strong><code>irtk --config-options=overlapping_layers=false\;num_layers=8\;layering_strategy=exponentially-increasing --layerify</code></strong></p>

<p>This particular command will not create overlapping layers (each layer will only have unique docIDs), and each list will have at most 8 layers, with an exponential number of docIDs in subsequent layers.</p>

<h1>Index Slices</h1>

<p>An index slice is a complete and queryable index, consisting of the following files:
  * <strong><code>[</code>index_name<code>]</code>.idx<code>[</code>.x.y<code>]</code></strong>: The .idx extension is for inverted index files.
  * <strong><code>[</code>index_name<code>]</code>.lex<code>[</code>.x.y<code>]</code></strong>: The .lex extension is for lexicon files.
  * <strong>index.dmap_basic</strong>: The .dmap_basic and .dmap_extended extensions are for document map files. A .dmap_basic file consists of document lengths and offsets into the .dmap_extended files.
  * <strong>index.dmap_extended</strong>: The .dmap_extended file consists of document URLs and document TREC numbers.
  * <strong><code>[</code>index_name<code>]</code>.meta<code>[</code>.x.y<code>]</code></strong>: The .meta extension indicates that the file is a meta file, which holds configuration information about how the index was constructed and index statistics.
  * <strong><code>[</code>index_name<code>]</code>.ext<code>[</code>.x.y<code>]</code></strong>: The .ext extension is a file generated during the layering process which holds information about the partial BM25 scores of each block and each chunk in the index.</p>

<p>A fully merged index will not have the <code>[</code>.x.y<code>]</code> extension. The x and y are simply numbers which are assigned by the index merger to distinguish indices. The initial indices, resulting from the indexing step have x equal to 0, and y is just an incrementing index count. Each pass that the merger makes over the index collection will result in an incrementing x, and y is still just an index count within that pass.</p>

<p>Index slices can be merged into larger index slices, as is described in the merging section.</p></markdown-widget>
