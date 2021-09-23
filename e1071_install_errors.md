# Dealing with errors installing the e1071 package

## xcrun:error: invalid active developer path 
I came across this error when downloading the NeuroDecodeR package. To resolve the issue, open Terminal, and run the following command:

> xcode-select --install

This will download the Command Line Tools package and hopefully resolve the issue.

<p>

For more information, visit [this page](https://apple.stackexchange.com/questions/254380/why-am-i-getting-an-invalid-active-developer-path-when-attempting-to-use-git-a).

