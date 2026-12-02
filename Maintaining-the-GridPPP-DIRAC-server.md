**Hardware**

The Imperial DIRAC server consists of 4 machines: <br>
dirac01 (configuration server, main DIRAC server) <br>
dirac02 (second DIRAC server, for load balancing etc) <br>
diracdb (hosts the databases) <br>
diracweb (hosts the webserver) <br>

### Restarting DIRAC ###
To restart DIRAC: <br>
as user 'dirac' in /opt/dirac/:
<pre>
killall -SIGHUP runsvdir
source bashrc
runsvdir /opt/dirac/startup &
</pre>
To restart a component:
```runsvctrl t /opt/dirac/startup/Transformation_InputDataAgent/```

### Updating the DIRAC install ###
Note: dirac01 and dirac02 should always run the same version of the DIRAC software. Whatever you do it helps having a clean shell without the cursed bashrc having been invoked. <br>
<pre>
cd /opt/dirac/DIRAC
git status
git fetch
git checkout v8.0.48 (pick the correct version)
find . -iname '*.pyo' -delete
[restart dirac]
</pre>
and the GridPP module
<pre>
cd /opt/dirac/GridPPDIRAC
git status
(fix any issues)
git fetch
git pull
find . -iname '*.pyo' -delete
[restart dirac]
</pre>

Note that for new DIRAC commands ('dirac-populate-component-db'), only the relevant python files are downloaded. To make the actual commands run:
<pre>
dirac-deploy-scripts
</pre>

### Update the pilot and diracos version ###
The pilot version is specified here: Operations -> GridPP -> Pilot <br>

<pre>
1. stop DIRAC: killall -SIGHUP runsvdir
2. remove diracos dir: rm -rf diracos
3. get the .sh file back (note the "latest", can be replace by version):
   curl -LO https://github.com/DIRACGrid/DIRACOS2/releases/latest/download/DIRACOS-Linux-$(uname -m).sh
4. and reinstall diracos: bash DIRACOS-Linux-$(uname -m).sh
5. rm DIRACOS-Linux-$(uname -m).sh
6. source bashrc (in a UI user: source diracos/diracosrc)
7. check that you are on the branch that you expect: cd DIRAC; git status; cd ..
8. If there are any un-merged changes, check out the original files first, as otherwise pip tries (and often fails) to be clever with the versions. Stash the changed files if necessary.
9. install from your local branch: pip install -e DIRAC[server] (for UI: pip install -e DIRAC)
10. install the rest of it: pip install -e GridPPDIRAC;  pip install -e WebAppDIRAC
11. restart DIRAC: runsvdir /opt/dirac/startup &
</pre>

### Testing pilot code ###
Under Operations/GridPP/Pilot set (substitute repo and branch as needed)

```pilotRepo = https://github.com/sfayer/Pilot.git```                                                                                                                                                                         
```pilotRepoBranch = sysconfgix```

### Fix a broken database entry ###
List the _directory_ the suspicious file is in via dirac-dms-filecatalog-cli, and take a note of the DirID:
<pre>
FC:/> ls /lz/data/raw/SR3/202405/lz_202405271637_016490/
Error: Server error while serving listDirectory: File entry for 'lz_202405271637_016490_000907_raw.root' is corrupt (DirID 2614189), please contact the catalog administrator
</pre>

On diracdb:
<pre>
mysql
use FileCatalogDB
select * from FC_Files where DirID=2614189 and FileName='lz_202405271637_016490_000907_raw.root';
+----------+---------+-----------+-----+-----+--------+----------------------------------------+
| FileID   | DirID   | Size      | UID | GID | Status | FileName                               |
+----------+---------+-----------+-----+-----+--------+----------------------------------------+
| 65222228 | 2614189 | 106886688 | 182 |  24 |      1 | lz_202405271637_016490_000907_raw.root |
+----------+---------+-----------+-----+-----+--------+----------------------------------------+

If there is more than one, just delete the higher numbered ones:
delete from FC_Files where FileID = 65222238;

insert a dummy entry (use FileID from previous command, GUID can stay the same, but don't forget the last step where the file is deleted!):
MariaDB [FileCatalogDB]> insert into FC_FileInfo VALUES(65222228, 'd0ee8cfd-d20a-4213-90a6-d0fcfbf7622d', '0000000', 'Adler32', 'File', NOW(), NOW(), 509);
</pre>

Usually there is no actual file associated with the corrupted entry, so the catalogue entry should be deleted using dirac-dms-filecatalog-cli:

<pre>
FC:/> ls /lz/data/raw/SR3/202405/lz_202405271637_016490/lz_202405271637_016490_000907_raw.root
-rwxrwxr-x 0 lzproddatatransfer.grid.hep.ph.ic.ac.uk lz_production 106886688 2024-05-29 14:45:07 lz_202405271637_016490_000907_raw.root
FC:/> rm /lz/data/raw/SR3/202405/lz_202405271637_016490/lz_202405271637_016490_000907_raw.root
</pre>

```dirac-dms-remove-files  /lz/data/raw/SR3/202405/lz_202405271637_016490/lz_202405271637_016490_000907_raw.root``` will also work.

### More database fun ###
How to list all  zero length files with full LFN for a given user group
<pre>
SELECT CONCAT(CONCAT(DirName, "/"), FileName) as LFN FROM FC_Files INNER JOIN FC_DirectoryLevelTree ON FC_Files.DirID = FC_DirectoryLevelTree.DirID WHERE FC_Files.GID=5 AND FC_Files.Size = 0;
</pre>

How to write database output to a file
<pre>
MariaDB [FileCatalogDB]>\T myout.txt [enter]
</pre>

### Check the logs ###
Looking at a specific SiteDirector: <br>
tail -n 100 -f /opt/dirac/startup/WorkloadManagement_SiteDirectorGridPP/log/current <br>
GridPPDIRAC code: <br>
tail -n 100 -f /opt/dirac/startup/Configuration_AutoBdii2CSAgent/log/current <br>


### Adding a new VO ###
(example taken from the LZ VO, from memory, so probably incomplete) <br>
on dirac01: <br>
add VO to /etc/vomses and /etc/grid-security/vomsdir  (as root) <br>

on the webinterface (as dirac_admin): <br>
```
Registry -> Groups: create lz_pilot and lz_user with all options. Add dirac pilot user to the pilot group. 
Registry -> VO: add lz with all options and subfolder VOMSServers <br>
Registry -> VOMS -> Mapping: add lz_user (note: we fill the pilot group by hand as we don't want the userandgroups script to fill it automatically)
Registry -> VOMS -> URLs: add lz folder with all options 
Operations: add lz folder with all options 
Systems -> WorkLoadManagement -> Production -> Agents: add folder SiteDirectorLz with all options
```

Make a SiteDirector (from a DIRAC ui): <br>
<pre>
source bashrc
dirac-proxy-init -g dirac_admin
dirac-admin-sysadmin-cli --host dirac01.grid.hep.ph.ic.ac.uk
[dirac01.grid.hep.ph.ic.ac.uk]> install agent WorkloadManagement SiteDirectorLsst -m SiteDirector
agent WorkloadManagement_SiteDirectorLsst is installed, runit status: Run 
</pre>

Restart the UsersAndGroups Agent to populate the new groups.<br/>
Once the VO configuration is complete restart the BDII2CS agent. <br/>
In fact it's probably best to restart DIRAC and to be done with it... </br> 

(Obsolete in v7r3) Upload a pilot proxy (on dirac01 as 'dirac'): <br>
<pre>
dirac-proxy-init -C /etc/grid-security/pilotcert.pem -K /etc/grid-security/pilotkey.pem -g lz_pilot -M -U -r
</pre>

Make a top level directory on the file catalogue (from a dirac UI):
<pre>
source bashrc 
dirac-proxy-init -g dirac_admin 
dirac-dms-filecatalog-cli 
mkdir [voname] 
chgrp voname_user [VO]
ls -l
</pre>

If a new VO adds new sites, make sure to enable them (from a dirac ui): dirac-admin-allow-site LCG.MA-01-CNRST.ma "magrid1"

### Registering a file in the DIRAC file catalogue ###

For those situations when a file is on an SE but not in the DIRAC file catalogue.... <br>
* File copied to SE without DIRAC involvement: <br>
```gfal-copy-vvv -b -D srmv2 somefile srm://gfe02.grid.hep.ph.ic.ac.uk:8443/srm/managerv2?SFN=/pnfs/hep.ph.ic.ac.uk/data/comet/comet.j-parc.jp/user/daniela.bauer/some.test.file ```

```[...]```

```# streams: 1```
       ```941720 bytes   3628.98 KB/sec avg   3628.98 KB/sec inst```

* Register the file by hand 
[on dirac ui] <br>
dirac-dms-filecatalog-cli <br>
FC:/> register file /comet.j-parc.jp/user/daniela.bauer/some.test.file srm://gfe02.grid.hep.ph.ic.ac.uk:8443/srm/managerv2?SFN=/pnfs/hep.ph.ic.ac.uk/data/comet.j-parc.jp/user/daniela.bauer/some.test.file 941720 UKI-LT2-IC-HEP-disk <br>
File successfully added to the catalog <br>
exit <br>

* To check if it worked, on the DIRAC ui: <br>
dirac-dms-get-file /comet.j-parc.jp/user/daniela.bauer/some.test.file

### Enabling and Banning ###
* Enable/Ban a site
On a DIRAC ui: <br>
source diracos/diracosrc <br>
dirac-proxy-init -g dirac_admin <br>
dirac-admin-allow-site LCG.RAL-LCG2.uk "Test" <br>
dirac-admin-ban-site LCG.RAL-LCG2.uk "Test" <br>

* Ban a CE, rather than a site
 * Systems ->Configuration -> Agents -> AutoBdii2CSAgent -> BannedCEs
 * Restart the AutoBdii2CSAgent


### Install a new database/service etc ###
On a dirac UI of your choice...
<pre>
source bashrc
dirac-proxy-init -g dirac_admin
dirac-admin-sysadmin-cli --host dirac01.grid.hep.ph.ic.ac.uk
[dirac01.grid.hep.ph.ic.ac.uk]> install db InstalledComponentsDB
MySQL root password: [go find password in config file]
Adding to CS Framework/InstalledComponentsDB
Database InstalledComponentsDB from DIRAC/FrameworkSystem installed successfully 
</pre>
Edit the automatic entry under 'Host' in the config file (Systems -> Framework -> Production -> Databases) to contain the actual database machine. <br>
Now install the service:
<pre>
[dirac01.grid.hep.ph.ic.ac.uk]> install service Framework ComponentMonitoring
</pre>
In order to install something from the GridPP package, it needs to be present in the UI:
git clone https://github.com/ic-hep/GridPPDIRAC.git
and then edit etc/dirac.cfg and add ExtraModules = GridPP
<pre>
[diracdev.grid.hep.ph.ic.ac.uk]> install agent Configuration UsersAndGroupsAgent
</pre>

### Ports ###

Framework/ProxyManager: 9152<br>
Framework/SystemAdministrator: 9162


### Enabling Unit Tests ###
Needs: [travis.yml](https://github.com/ic-hep/GridPPDIRAC/blob/master/.travis.yml), [pytest.ini](https://github.com/ic-hep/GridPPDIRAC/blob/master/pytest.ini), [requirements.txt](https://github.com/ic-hep/GridPPDIRAC/blob/master/requirements.txt) and files ending in _test e.g. [HelloWorldAgent_test.py](https://github.com/ic-hep/GridPPDIRAC/blob/master/FrameworkSystem/Agent/HelloWorldAgent_test.py) <br>

[GridPPDIRAC](https://travis-ci.org/ic-hep/GridPPDIRAC) on travis (use GitHub to log in).
<br><hr>

