# HierarchyPluginKiller
## Purpose
In a complex CI environment, for each commit several builds and tests are triggered to verify the commit. The purpose is to give feedback to the developer, if the commit is valid or not. There are two prevalent opposing views, on what the developer expects:

Either the developer wants as **much** feedback as possible for each commit, or he wants feedback as **fast** as possible.

If the target is to provide feedback as fast as possible, all testing can be stopped on the first failed build/test job. This is where this plugin comes into play:
If configured accordingly, the plugin will kill all upstream- and downstream jobs of a failing job.

## Usage
The plugin is implemented with flexibility and simplicity in mind. Therefore, the behaviour is controlled by environment variables set for each job; environment-variables can easily be passed down a job hierarchy, overwritten for a sub-hierarchy or defined globally if desired. 
All variables used by the plugin are flags, which are considered to be set when their value is the text "true".

Supported / evaluated variable names are:
* ENABLE_HIERARCHY_KILLER: If not set for a started job, this job is ignored by the plugin. If you want to experiment without changing global behaviour, is should be save to just not set this variable globally.
* HIERARCHY_KILLER_KILL_DOWNSTREAM: If set, all direct downstream of current job will be aborted if the current build result of current job is worse than threshold. (Default threshold is "UNSTABLE", other jobs are only aborted if current build result is worse than UNSTABLE.)
* HIERARCHY_KILLER_KILL_UPSTREAM: If set, the direct upstream of current job will be aborted if the current build result of current job is worse than threshold.(Default threshold is "UNSTABLE", other jobs are only aborted if current build result is worse than UNSTABLE.)
* HIERARCHY_KILLER_KILL_UNSTABLE: Set threshold to PASSED; kill upstream/downstream if current job is unstable.

## Status
This plugin was successfully tested with freestyle- and [multi-configuration jobs](https://wiki.jenkins-ci.org/display/JENKINS/Matrix+Project+Plugin), it is known to work without problems with the [Cloudbees Folder Plugin](https://wiki.jenkins-ci.org/display/JENKINS/CloudBees+Folders+Plugin) and the [Parameterized Trigger Plugin](http://wiki.jenkins-ci.org/display/JENKINS/Parameterized+Trigger+Plugin).

### Backlog
* Code cleanup