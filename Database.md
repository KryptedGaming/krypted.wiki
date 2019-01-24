# Fundamentals
* Lean on Django's User and Group models to make our applications portable
* Utilize many-to-many and one-to-one on **external application models** to avoid two-way dependencies
* Utilize ModelInfo() models to extend functionality or add additional fields 

# Core
* UserInfo()
  * Holds existing User fields, O2O to User
* GroupInfo()
  * Holds existing Group fields, O2O to Group
* GroupRequest()

# Modules
### Guilds Module
* Guild()
  * M2M to users contained in the guild, `related_name=guilds_in`
  * M2M to users managing the guild, `related_name=guilds_managing`
* GuildApplication()
  * ForeignKey to user who owns the application, `related_name=applications`
  * ForeignKey to user who processes the application, `related_name=assigned_applications`
* GuildApplicationTemplate()
* GuildApplicationQuestion()
* GuildApplicationResponse()

### Engagement Module
* Event()
  * M2M to users attending the event, `related_name=events_participated`
  * M2M to users registered for the event, `related_name=events_registered`
* Survey()
  * M2M to users participating in the survey, `related_name=surveys_participated`
  * M2M to users who started the survey, `related_name=surveys_registered`

### Statistics Module
Dependencies: Engagement Module
Optional Dependencies: Guild Module

* UserStatistic()
  * O2O to User, `related_name=user_statistic`
* GuildStatistic() 
  * O2O to Guild, `related_name=guild_statistic`

### Discord Module 
* DiscordGroup()
  * O2O to Group, `related_name=discord_group`
* DiscordUser()
  * O2O to User, `related_name=discord_user`

### Discourse Module 
* DiscourseGroup()
  * O2O to Group, `related_name=discourse_group`
* DiscordUser()
  * O2O to User, `releated_name=discourse_user`

# Migration
Migration will be fairly painful. JSON dump of course...

* Users need to be broken up into Django Users and UserProfiles
* Groups need to be broken up into Django Groups and GroupProfiles
* All Guild models must be migrated due to application change
* Event() and Survey() must be migrated due to application change
* Discord and Discourse models must be copied over