Download [Eclipse 4.5.1](http://download.eclipse.org/eclipse/downloads/drops4/R-4.5.1-201509040015/)

Change directory to [ECLIPSE_WORKSPACE_PATH]

<pre>
#git clone git://git.eclipse.org/gitroot/tracecompass/org.eclipse.tracecompass.git
</pre>

Change directory to [TRACECOMPASS_REPO_PATH]

<pre>
mvn clean install -Dmaven.test.skip=true
</pre>