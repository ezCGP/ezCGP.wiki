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
At the beginning of each semester we will branch off master to create a development branch named 'YYYYz-stable' where 'YYYY' is the year and 'z' is F for Fall or S for Spring.

Then throughout the semester each individual will work through some logged GitHub issue and create a branch named 'feature/##-issue_name' for the issue number and name/description...see more [HERE](https://github.com/ezCGP/ezCGP/wiki/Github-Flow:-Committing-Code) on that. 

At the end of the semester, all final code will get merged into the respective 'YYYYz-stable' branch through pull requests (after code has been tested), feature branches will get deleted, and then the 'YYYYz-stable' branch will be merged into master.
