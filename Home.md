Welcome to the ezCGP wiki!

# Quick Links

* GaTech Github [emade/ezCGP](https://github.gatech.edu/emade/ezCGP)
* [Thur Meeting Notes](https://drive.google.com/drive/folders/1kJ3L8ubwxP4ov4qmJLcRFzgUQbDGO0ec?usp=sharing)
* VIP [Home](https://vip.gatech.edu/wiki/index.php/Automated_Algorithm_Design) Page, [Weekly Updates](https://vip.gatech.edu/wiki/index.php/Fall_2020_Sub-team_Weekly_Reports#EZCGP) Page, and [Notebooks](https://vip.gatech.edu/wiki/index.php/Notebooks_Fall_2020)
* [Design Doc](https://docs.google.com/document/d/1X8jGDXHAKkMBgOCYCtgT5v-wSqSLjVhxtZnGqr2hwz4/edit#)
* [Other Misc Google Drive](https://drive.google.com/drive/folders/1vR4CSVpKVIZpGTjfyv1O_9NcFC9-XakX)

# "I'm having trouble push-ing"

Make sure you are on the Georgia Tech network; if you're off campus, [install AnyConnect VPN](https://faq.oit.gatech.edu/content/how-do-i-get-started-campus-vpn).

Try re-adding your ssh keys...
```
$ eval `ssh-agent -s`
$ ssh-add ~/.ssh/id_rsa ~/.ssh/id_rsa_gatech
$ git push origin [BRANCHNAME]
```
Contact Rodd on slack...be sure to @ him or send a direct message.

# Repo + Branch Rules
Our convention has been to create a new branch off master at the beginning of each semester called "YYYYS/F-stable". The expectation is that at the beginning of the semester, we will identify several projects to work on and task individuals to each. Then each project will create their own branch off "YYYYS/F-stable" and replace 'stable' for their project name. Each individual will regularly contribute to their project branch and at the end of the semester we will create a series of pull requests to merge our work into the stable branch before we update the master with the stable branch.
