Our [pipeline](https://github.com/inginerie-software-22-23/MetaMarian/blob/main/.github/workflows/main.yml) implements build & deploy jobs, using **GitHub Actions**.  
We use some PowerShell scripts that access UiPathCLI, in order to 'simulate' a UiPath plugin, that is unfortunately not available yet. 

The pipeline is triggered at any push done on the main branch.  
Jobs of pipeline include:  
- print-details: like a sanity check at the beginning  
- clean: responsible of cleaning previous run  
- build-uipath-nuget-package: does the actual building steps
- publish-uipath-nuget-package: publishes the package built on our Orchestrator account  

The credentials of our Orchestrator have been stored using GitHub secrets.

[Demo](https://drive.google.com/file/d/1nWkt1zyYVM0DZqvhsTkYo2HcNyZ2xCl_/view?usp=sharing)