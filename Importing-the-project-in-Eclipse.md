# Contents
1. [Requirements](#requirements)
2. [Steps](#steps)
   * Clone the repository
   * Import the projects from the cloned repository as existing Maven projects into your workspace
   * Run project SLRTools as Maven install

---

## Requirements

**Java**

Download and install the latest version of the JDK 7.

**IDE**

Download and install Eclipse IDE Luna for Java EE Developers from http://www.eclipse.org/downloads/

## Steps

[1] Clone the repository
  - Copy the repository URL in the clipboard (Ctrl + c): `https://github.com/unicesi/slr-tools`
  - In Eclipse, open the GIT perspective and right-click inside the left panel (Git Repositories), then click in the popup option **Paste Repository Path or URI**. 
  - Fill the text fields in the emergent window (you can skip the port field) and click _Next_.
  - Select the **master** branch and click _Next_.
  - Provide a directory for the repository and click _Finish_.

[2] Import the projects from the cloned repository as existing Maven projects into your workspace

  - Right click over the cloned repository and select `Import projects`, then select the option `Import existing projects` and click _Next_.

Wait for the workspace to build.

[3] Once you have imported the existing projects in Eclipse, select the project **SLRTools** and right click over it. Go to `Run as` and select `Maven install`. The application executable jar files, libraries and configuration file should be placed in the project **SLRToolsDistribution** inside the `target` folder. A README file is included in this folder with information regarding system requirements and running steps.