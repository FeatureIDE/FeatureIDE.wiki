<!-- Breadcrumb -->
[**Getting started**](https://github.com/FeatureIDE/FeatureIDE/wiki#getting-started) » [**Preparing Eclipse**](https://github.com/FeatureIDE/FeatureIDE/wiki/Preparing-Eclipse)

<!-- Introduction -->
Setup guide to develop FeatureIDE and new extensions with eclipse.

### Quick navigation
1. [Preparing Eclipse](https://github.com/FeatureIDE/FeatureIDE/wiki/Preparing-Eclipse#preparing-eclipse)
2. [Getting FeatureIDE sources](https://github.com/FeatureIDE/FeatureIDE/wiki/Preparing-Eclipse#getting-featureide-sources)
3. [Run configuration](https://github.com/FeatureIDE/FeatureIDE/wiki/Preparing-Eclipse#run-configuration)

***

## Preparing Eclipse

1. You do not need to configure Eclipse yourself. We have prepackaged versions for all operating systems available on [our website]( https://featureide.github.io/#download). Download the latest version of "Eclipse with FeatureIDE, JDT, CDT, and AJDT". If you want to create your own version, or find out how we created these, check out the [FeatureIDE Installation and Update](https://github.com/FeatureIDE/FeatureIDE/wiki/FeatureIDE-Installation-and-Update) wiki page. 

2. Unzip eclipse into a folder where you have full permissions (it is recommended not to use the "program files" folder). If you did not get a prepackaged version, as recommended in step 1, **make sure you have FeatureIDE, CDT, and AJDT installed** before continuing.

3. Create shortcut to start eclipse with the folowing VM options:
 
   `- vmargs -Duser.name="Name Surname"`

   Alternatively, add the following line to `eclipse.ini`:

   `-Duser.name=Name Surname`
   
   Eclipse will automatically insert you name as author if you create a new Class

4. Start Eclipse and create a new workspace
   
   It is recommended to use a folder that is not indexed by Windows as this may cause interactions with git


## Getting FeatureIDE sources
1. Checkout the FeatureIDE repository
   * If you aim to change FeatureIDE code create a fork in advance
   * Open the view "Git Repositories" through **Window -> Show View -> Others... -> Git -> Git Repositories** <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/git_repos.png">
   * Click on "Clone a Git Repository" and then "Clone URI" <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/clone_uri.png">
   * Use URI [https://github.com/FeatureIDE/FeatureIDE](https://github.com/FeatureIDE/FeatureIDE) or URI of your own fork <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/clone_git.png">
   * Choose a path for cloning the FeatureIDE repository
2. Configure Working Sets as top level elements in Package Explorer (for better overview on plug-ins and tests) <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/workingsets.png">
3. Create Working Sets for plug-ins and tests <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/workingsets2.png">
4. Import the plug-ins from the subfolder "plugins"
   * Right click on the Working Set in Package Explorer <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/import.png">
   * Import existing projects of your chosen path into workspace <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/import2.png">
   * Do not search for nested projects to not import
   * We recommend to import all plug-ins <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/import3.png">
5. Import the tests from the subfolder "tests" (analog to previous step)  <img src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/Installation/import4.png">

## Run configuration
1. Create a new run configuration to start Eclipse with FeatureIDE plug-ins

   1. Run > Run Configurations... 
   - Double click on Eclipse Application
- Specify VM arguments at the "Arguments" page:

   -Dosgi.requiredJavaVersion=1.7<br>
   -Xmx1g<br>
   -XX:MaxPermSize=256M (only required for Java 7 and lower)
- Enable tracing at the "Tracing" page

   1. select the check box "Enable tracing"
   - select all plug-ins starting with de.ovgu.featureide
- run the eclipse application	
   a second eclipse will start with all FeatureIDE plug-ins from your workspace
- open the FeatureIDE perspective
<!-- Quick-Navigation-Table -->

### Quick-Navigation:
<table>
	<tr>
		<th>1. Setup Eclipse</th>
		<th>2. Checkout FeatureIDE sources</th>
		<th>3. Setup FeatureIDE</th>
	</tr>
	<tr>
		<td width="160px">
			<p align="center">
				<img src="https://eclipse.org/downloads/images/committers.png">
			</p>
		</td>
		<td width="160px">
			<p align="center">
				<img height="70" width="140" src="https://github.com/FeatureIDE/FeatureIDE/wiki/Assets/FeatureIDElogo.png">
			</p>
		</td>
		<td width="160px">
			<p align="center">
				<img src="http://help.eclipse.org/luna/topic/org.eclipse.jdt.doc.user/images/org.eclipse.jdt.debug.ui/etool16/run_exc.png">
			</p>
		</td>
	</tr>
	<tr>
		<td>
			<a href="/FeatureIDE/FeatureIDE/wiki/Eclipse-for-Committers">Eclipse for Committers</a>
		</td>
		<td>
			<a href="/FeatureIDE/FeatureIDE/wiki/Checkout-FeatureIDE-sources">Checkout FeatureIDE sources</a>
		</td>
		<td>
			<a href="/FeatureIDE/FeatureIDE/wiki/Run-configuration">Run Configuration</a>
		</td>
	</tr>
</table>
<!-- Addition Content -->