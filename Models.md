Proposed models for Authentication 3.0

## Basic Models

```
User(contrib.django.auth.User) {
 // basic
 avatar: urlfield,
 biography: charfield,
 timezone: charfield, (US, EU, AU)

 // social 
 discord: foreignkey property,
 discourse: foreignkey property,
 -- twitch: foreignkey property, 
 -- steam: foreignkey property
}
```

```
Group(contrib.django.auth.Group) {
 // basic
 guild: one2one, nullable
 description: charfield
 type: charfield // public protected private 
 managers: M2M users
}
```
```
Event() {
 // basic
 user: one2one
 guild: one2one, nullable
 date: datetime
 name: charfield
 description: charfield

 // authentication
 password: charfield
 value: integerfield
}
```

```
Guild() {
 """
 Made to be built around a certain game or idea.
 """
 # basic information
 image: urlfield
 slug: charfield
 date_formed: datetime
 group: one2one # link the main group
}
```


## Functional Models
```
GroupRequest() {
 # authentication
 request_user: foreignkey
 request_group: foreignkey

 # management
 response_user: foreignkey
 response_action: charfield // pending accepted rejected retracted
 response_date: datetime
}
```

```
GuildApplicationTemplate() {
 guild: one2one
 questions: many2many
}
```

```
GuildApplicationQuestion() {
 name: charfield
 help_text: charfield
 type: charfield // response modal
 modal_choices: charfield
}
```

```
GuildApplicationQuestionResponse() {
 question: one2one
 application: one2one
 response: textfield
}
```

```
GuildApplication() {
 status: charfield // pending accepted rejected
 request_user: one2one
 request_date: datefield
 response_user: one2one
 response_date: datefield
}
```
## Abstract Models

```
ModuleUser(){
 """
 User for third-party modules like Discourse, Discord, and Slack.
 """"
 external_id: integer, null
 user: one2one

 class Meta:
  abstract=true
}
```

```
ModuleGroup() {
 """
 Group for third-party modules like Discourse, Discord, and Slack.
 """"
 external_id: integer, null
 group: one2one
}
```

# Game Models
## EVE Online
```
EveToken() {
 // same as v2
}
```

```
EveCharacter() {
 // same as v2
}
```

```
EveCorporation() {
 // same as v2
}
```

