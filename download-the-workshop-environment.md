### Download the SMBE 2024 EnsemblLite & Cogent3 Workshop environment

> **Warning**
> You should download complete this setup while at your home institution. If you can, plug your computer into an ethernet cable to speed up the download.

Download the repository as a [zip file](https://github.com/cogent3/SMBE2024Workshop/archive/refs/heads/main.zip) and unpack it on your local machine.

That will create a folder SMBE2024Workshop  with the following files/directories:

* **.devcontainer/** a "hidden" directory containing the configuration to create an isolated environment in VS Code for the workshop

* **data/** a directory containing a sample configuration files for downloading and installing EnsemblLite databases.

* **setup_scripts** contains a script that is executed during the Docker build step. This downloads `apes_112.tar.gz` to `data/apes_112.tar.gz `. This is a limited EnsemblLite installation of 3 great ape genomes, totalling about 2.8GB.

For more information on Working with the Cogent3 Workshop 2023 isolated environment, see [[Working with EnsemblLite and Cogent3]]