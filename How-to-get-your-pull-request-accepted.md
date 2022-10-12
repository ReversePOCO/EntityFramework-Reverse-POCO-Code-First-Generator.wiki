Have a read of [How to write the perfect pull request](https://github.com/blog/1943-how-to-write-the-perfect-pull-request)

My requirements are simple:

1. Please edit the **Generator** project files! I have a build script which takes the Generator code and creates the `EF.Reverse.POCO.v3.ttinclude` file. So editing and debugging are all done within the C# **Generator** project.
1. Always keep the changes to a **minimum**, so I can see **exactly** what's changed in regard to the pull request. I.e. No whitespace tidy-up, etc.
1. No tabs, only spaces (4).
1. Only use C# 6 and below. Absolutely **no C# 7** because VS 2015 cannot support the syntax.
1. Don't move functions about, please leave them where they are.
1. No new .ttinclude files. This will always get rejected.
1. Don't be tempted to do a few different enhancements in one pull request. Have **one** pull request for **one** bug fix / enhancement.
1. As a thank you, all merged (accepted) pull requests will receive a one-year commercial licence.

Many thanks for taking the time to read this, and for wanting to contribute.