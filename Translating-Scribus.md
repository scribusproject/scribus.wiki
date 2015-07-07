### HowTo Translate

![transifex-pre-translate-dialog](https://cloud.githubusercontent.com/assets/4140247/8549002/e8889768-248d-11e5-9448-dee654993302.png

### Transifex Roles
http://docs.transifex.com/faq/#what-are-the-best-crowdsourcing-practices-for-translations 

-----
###FAQ
So what happens when a new translation source file is uploaded ? What happens to old translations:
If one chooses to [automatically update the source file](http://docs.transifex.com/faq/#update-source-files-automatically): 
* New strings will be added.
* Modified strings will be considered as new ones and added as well.
* Strings, which do not exist in the new source file (including ones which have been modified), will be removed along with their translations.

*However, old translations are kept in the [Translation Memory](http://docs.transifex.com/guides/localization#translation-memory-tm) of the project.*