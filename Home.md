# HierarchyPluginKiller
## Purpose
In a complex CI environment, for each commit several builds and tests are triggered to verify the commit. The purpose is to give feedback to the developer, if the commit is valid or not. There are two prevalent opposing views, on what the developer expects:

Either the developer wants as **much** feedback as possible for each commit, or he wants feedback as **fast** as possible.

If the target is to provide feedback as fast as possible, all testing can be stopped on the first failed build/test job. This is where this plugin comes into play:
If configured accordingly, the plugin will kill all upstream- and downstream jobs of a failing job.

## Usage
The plugin is implemented with flexibility and simplicity in mind. Therefore, the behaviour is controlled by environment variables set for each job; environment-variables can easily be passed down a job hierarchy, overwritten for a sub-hierarchy or defined globally if desired. 



## Status
This plugin was successfully tested with Matrix- and 
