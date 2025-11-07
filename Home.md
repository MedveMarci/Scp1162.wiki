Welcome to the SCP-1162 wiki!

# Default config
```yml
# Enable debug messages
debug: false
# How much damage should players get when using Scp-1162 without holding an item in hand (set to 0 to disable)
health_minus: 25
# The chance that the item disappears in % (set to 0 to disable)
percent_disappearing: 30
# What items should Scp-1162 be able to give
items_to_give:
- KeycardJanitor
- KeycardZoneManager
- KeycardScientist
- KeycardContainmentEngineer
- KeycardResearchCoordinator
- KeycardMTFPrivate
- KeycardMTFOperative
- KeycardMTFCaptain
- KeycardFacilityManager
- KeycardChaosInsurgency
- KeycardO5
- GunCOM15
- GunCOM18
- Painkillers
- Medkit
- Adrenaline
- SCP500
- SCP207
- AntiSCP207
- GrenadeHE
- GrenadeFlash
- Coin
- Flashlight
- Radio
# Message sent when interacting with Scp-1162 without holding an item in hand
damage_hint: <color=red>Dont stick your Hand in unknown holes ( ͡° ͜ʖ ͡° )</color>
# Message sent when interacting with Scp-1162
interaction_hint: <i>You put an item into </i><color=yellow>SCP-1162</color><i> and got Another!</i>
# Message sent when the item disappears
lost_item_hint: <color=red>You lost your item</color>
# This option is for a custom SCP-1162 location
custom_room_locations:
- room_name: Lcz173
  offset:
    x: 16.414
    y: 13.234
    z: 3.69
  rotation_x: 0
  rotation_y: 0
  rotation_z: 0
  chance: 100
```