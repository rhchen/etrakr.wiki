Download [Eclipse 4.5.1](http://download.eclipse.org/eclipse/downloads/drops4/R-4.5.1-201509040015/)

Change directory to [ECLIPSE_WORKSPACE_PATH]

<pre>
#git clone git://git.eclipse.org/gitroot/tracecompass/org.eclipse.tracecompass.git
</pre>

Change directory to [TRACECOMPASS_REPO_PATH]

Optional, checkout tag as branch, sometimes master build fails

<pre>
git checkout -b b1.1.0 v1.1.0
</pre>

Do a clean install w/o test, we just need the plugins

<pre>
mvn clean install -Dmaven.test.skip=true

</pre>

![](Build-From-Sources-images/01.gif)

Change directory to [ECLIPSE_WORKSPACE_PATH]

<pre>
#git clone https://github.com/rhchen/etrakr.git
</pre>

Do a clean verify w/o test
<pre>
mvn clean verify -Dmaven.test.skip=true

</pre>

Install m2e maven integration

![](Build-From-Sources-images/02.gif)

Import org.eclipse.tracecompass.target

From [TRACECOMPASS_REPO_PATH]/releng\org.eclipse.tracecompass.target

![](Build-From-Sources-images/03.gif)

Window -> Preferences -> API Baselines, choose Add Baseline from target platform

Window -> Preferences -> Plug-in Development -> Target Platform

Choose tracecompass-e4.5 as target

![](Build-From-Sources-images/04.gif)

Choose tracecompass-baseline-1.0, name and reset

![](Build-From-Sources-images/05.gif)

Import ALL traceompass plugins

Optional

Select ALL projects -> convert to maven projects, there are POM errors complained

![](Build-From-Sources-images/06.gif)

Choose tycho configuator and install

![](Build-From-Sources-images/07.gif)

Choose 

Project -> Clean -> Clean All Project, to a clean build
![](Build-From-Sources-images/05.gif)