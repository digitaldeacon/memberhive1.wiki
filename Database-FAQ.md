We are using [LoopBack](https://docs.strongloop.com/display/public/LB/LoopBack) for our backend server.

* All the models are in `/common/models`. 
* Some LoopBack specific stuff is in `/server`.
* The list of the exposed models is in `/server/model-config.json`.

# Relations

## Polymorphic

### Belongs To
Example:

note.json
```json
"relations": {
    "notable": {
      "type": "belongsTo",
      "polymorphic": true
    }
}
```

person.json
```json
"relations": {
    "groups": {
      "type": "hasMany",
      "model": "Group",
      "polymorphic": "groupable"
    }
}
```

