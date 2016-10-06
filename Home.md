Most useful API methods from module svnHelper:


| Name| Arguments|Return values| comments|
| ------------- |:-------------:| -----:|-----:|
|checkoutToTempDir 		|( originUrl )                                  |a sandbox directory under /tmp |the directory is obtained via mktemp|
|doesUrlExist 			|( url ):                                       | bool | |
|exportToTempDir 		|( originUrl , targetBaseName )                 |a directory under /tmp |the new directory name has a suffix corresponding to targetBaseName |
|getNodesFromSvnFolder 	|(originSvnFolderUrl)                           | [] |The names of all nodes under the URL which must be a folder|
|getSvnPassword 			|( svnUser )                                    |password string|prompts the user to enter the SVN password interactively. However, if the environment variable SVN_PASSWORD has been set, that value will be used if the user simply hits Enter|
|svnQuery 				|( queryArgs = [], useShellFeatures = False )   |rc, msgLines, errLines|Runs a svn command implicitly containing the accout credentials so queryArgs can simply be e.g. [ 'export' 'myUrl' ]. rc is the return code of the line command "svn", msgLines is the content of stdout, errLines of stderr.|


