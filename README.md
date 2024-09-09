# BCN-2024SS-TeamWeiss-InfluenzaConnect
InfluenzaConnect: Strategische Vernetzung von Unternehmen und Influencern


## Anleitung
> [!NOTE]
> Repo clonen, am Besten mit SSH (dazu muss ein SSH-Key in euren Profil hinterlegt werden). 
> Notfalls mit HTTPS clonen.
> 
> - MAC-User - Projekt-Setup:
> ```Shell
> > cd devenv
> > chmod +x setup_devenv.sh
> > ./setup_devenv
> ```
> alle anderen skripts die ihr benutzen wollt auch erst mit chmod +x ausführbar machen
> - Windows-User - Projekt-Setup mit WSL:
> ```Shell
> > cd devenv_windows
> > wsl bash setup_devenv.sh
> ```
> 
> - Windows-User - Projekt-Setup mit PowerShell:
> ```PowerShell
> > cd devenv_windows
> > .\setup_devenv.ps1
> ```

**Docker-Container Herunterfahren:**\
`teardown_devenv.sh` fährt die mit `setup_devenv.sh` gestarteten Docker-Container herunter. 
`total_teardown_devenv.sh` löscht die Docker-Images/ Docker-Builds, sowie die Virtuelle venv-Umgebung von Python. Diese können dann anschließend wieder mit `setup_devenv.sh` erstellt werden. 

<!-- [Link zur React App](127.0.0.1:3000) -->
