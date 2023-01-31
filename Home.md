# The encode2m4v wiki!

Just starting to learn bash scripting... I thought I would create a script that would encode video files and I have been using HandBrake to do this in the past.

This Wiki needs the following sections:

### Introductory Information
  Transcodes files and recurses folders in current directory "." (or
  "root directory".) Finds all .mp4 (or "--inext") files and transcodes
  them into an .m4v (or "--ext") file using the "HQ 1080p30 Surround"
  (or --preset) HandBrakeCLI preset. Originally meant to be copied to the
  directory to start the recursive search (root) and run from there, it
  also has command line switches (arguments) which can be passed in to set
  the "root" folder and other switches to set processing options.

### Installation
  - download encode2m4v.sh
  - chmod u+rx encode2m4v.sh
  - ./encode2m4v.sh

### Installation Requirements 
   - Download - [HandBrakeCLI](https://handbrake.fr/downloads2.php)
   - Installation Instructions - [Download and Install HandBrake](https://handbrake.fr/docs/en/latest/get-handbrake/download-and-install.html)
   - Tips - [CLI Options](https://handbrake.fr/docs/en/latest/cli/cli-options.html)

   - FOR WINDOWS USERS -  [Install WSL and Ubuntu for BASH](https://learn.microsoft.com/en-us/windows/wsl/install)

### Usage Information

### Examples
   ./encode2m4v.sh "." -l "encode2m4v.log.json" -n -s ".srt" -c -o "../Processed/" -m "../Processed/" -r

