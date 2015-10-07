We are using [LoopBack](https://docs.strongloop.com/display/public/LB/LoopBack) for our backend server.

* All the models are in `/common/models`. 
* Some LoopBack specific stuff is in `/server`.
* The list of the exposed models is in `/server/model-config.json`.

# Relations

## Polymorphic

### Belongs To
#### Example:
```json
# note.json
"relations": {
    "notable": {
      "type": "belongsTo",
      "polymorphic": true
    }
}
```
```json
# person.json
"relations": {
    "groups": {
      "type": "hasMany",
      "model": "Group",
      "polymorphic": "groupable"
    }
}
```
#### Exposed API
![Exposed API by Person](http://i.imgur.com/sa98368.png)
![Exposed API by Notes](http://i.imgur.com/gd244un.png)
