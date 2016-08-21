With bugs and improvement ideas please use the Issues to report them.
Also, pull requests are welcome. :)

# Setup development environment
Install following tools:
 * Powershell v5 (Windows 10 has it by default)
 * Vagrant (https://www.vagrantup.com/downloads.html)
 * Oracle Virtualbox (https://www.virtualbox.org/wiki/Downloads)
 * A Git client (f.e. https://git-scm.com/download/win)

Then, install vagrant-reload plugin to Vagrant with command:

    vagrant plugin install vagrant-reload

Next, clone this git repository to your hard drive.

Finally open 'Vagrantfile' to a text editor and make sure WOTPATH variable points to your World of Tanks installation. If it does not, adjust the variable accordingly.

# Start VM
Next, you need to create a Virtual Machine (VM) which will house all programs and libraries required for TessuMod's development. To start, execute following command in the cloned repository folder:

    vagrant up

On first run this will take ~1 hour as it automatically:
 * creates a VM,
 * downloads and installs Windows 10 to VM,
 * downloads and installs tools like Python and Visual Studio,
 * downloads Qt and OpenAL Soft libraries, builds them and installs them

Once those are done running 'vagrant up' next time will just start the pre-existing VM, dropping execution time to less than 1 minute.

# Open Powershell prompt to VM
When the VM is running ('vagrant up' executed) you can open a Powershell prompt to the new VM. There are multiple ways to do that, but easiest is to execute following file from the repository folder in a Powershell prompt:

    .\vagrant-powershell.ps1

You should be then connected to VM and presented with prompt:

    [localhost]: PS C:\Vagrant>

C:\Vagrant is mounted to your cloned repository folder and any changes you do there will reflect to your repository folder as well.

# Compile, install and run tests

To compile and package everything, execute command:

    [localhost]: PS C:\Vagrant> python make.py build

To compile, package and install the mod to World of Tanks's installation directory, execute command:

    [localhost]: PS C:\Vagrant> python make.py install

You can also follow python.log for changes with command:

    [localhost]: PS C:\Vagrant> python make.py tail

For running unit tests and functional tests execute command:

    [localhost]: PS C:\Vagrant> python make.py tests

To start from clean table, without previous build artifacts and packages execute command:

    [localhost]: PS C:\Vagrant> python make.py clean

If you're lazy and don't care to install Visual Studio and Qt libraries (or just want a fast build) you can skip building of TessuMod's TeamSpeak Plugin with command:

    [localhost]: PS C:\Vagrant> python make.py --exclude-tags=tsplugin install

All taken together for fast testing of your changes:

    [localhost]: PS C:\Vagrant> python make.py --exclude-tags=tsplugin clean install tail

# Testing with a replay file
- Download a replay from http://wotreplays.eu/ and store it to you desktop.
- Run the replay file. While playing select two players, preferably from green team. I would suggest to pick the player who has made the replay file and another player who remains alive as long as possible and stays close to the first player.
- Open C:\Games\World_of_Tanks\res_mods\configs\tessu_mod\tessu_mod.ini and under [NameMappings] define following rules:
````
<your TS nickname>: <1st player name>
vagrant: <2nd player name>
````
- Open Powershell prompt to the repository folder.
- ````vagrant up````
- ````.\vagrant-powershell.ps1````
- ````.\tools\Execute-ManualTest.ps1 start````
- Start your TeamSpeak client and connect to server at address **localhost**. You should see another user named **vagrant** which is feeding audio to you.
- Start the replay file again.
- You can use command ````.\tools\Execute-ManualTest.ps1 pause```` to start/stop **vagrant** user's speech.
- When done, you can stop, and disconnect the **vagrant** user with ````.\tools\Execute-ManualTest.ps1 stop````.

# Shutting down the VM
Execute following command in your local machine within the repository folder:

    vagrant halt
