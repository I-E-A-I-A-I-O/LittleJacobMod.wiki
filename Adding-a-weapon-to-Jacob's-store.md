# Requirements
- Basic XML knowledge
- A text editor

# Weapon folders 
In these folders all the weapon files are stored, shotguns go in the shotgun folder, rifles in the rifles folder, and so on... They will be structured in the same way in the in-game menu, so if you add a shotgun in the rifles folder, then that shotgun will show up in the rifles submenu in-game as well.

![](https://i.imgur.com/Fjvyrbx.png)

MK2 and normal weapons are added in the same submenus in-game, the only difference is that MK2 weapons are added after the normal weapons, so they are at the bottom of the list.

# Weapon file structure
```xml
<Weapon>
  <Flags>
    <SaveFileWeapon>true</SaveFileWeapon>
    <Muzzle>false</Muzzle>
    <Clip>false</Clip>
    <Barrel>false</Barrel>
    <Grip>false</Grip>
    <Scope>false</Scope>
    <Camo>false</Camo>
    <Tint>false</Tint>
    <Flashlight>false</Flashlight>
    <Varmod>false</Varmod>
  </Flags>
  <Name>NAME</Name>
  <Hash>0</Hash>
  <Price>0</Price>
  <Attachments>
    <Tints>
      <Tint Price="0">Tint Name</Tint>
    </Tints>
    <Muzzle>
      <Attachment Name="None" Price="199">4294967295</Attachment>
      <Attachment Name="Name" Price="28000">0</Attachment>
    </Muzzle>
    <Clip>
      <Attachment Name="Name" Price="0">0</Attachment>t>
    </Clip>
    <Camos>
      <Colors>
        <Color Price="0">Color Name</Color>
      </Colors>
      <Styles>
        <Style Name="None" Price="199">4294967295</Style>
        <Style Name="Name" Price="0">0</Style>
      </Styles>
    </Camos>
    <Scope>
      <Attachment Name="None" Price="199">4294967295</Attachment>
      <Attachment Name="Name" Price="16000">0</Attachment>
    </Scope>
    <Varmod>
      <Attachment Name="None" Price="199">4294967295</Attachment>
      <Attachment Name="Name" Price="16000">0</Attachment>
    </Varmod>
    <Barrel>
      <Attachment Name="Name" Price="16000">0</Attachment>
    </Barrel>
    <Flashlight>
      <Attachment Name="None" Price="199">4294967295</Attachment>
      <Attachment Name="Name" Price="7000">0</Attachment>
    </Flashlight>
  </Attachments>
</Weapon>
```

## Flags
Flags are used to inform the script which components are valid for this weapon.
- Muzzle: Set whether or not this weapon has any muzzle attachments (suppressor, flat muzzle brake, etc...).
- Clip: Set whether or not this weapon has any clip components (extended clip, drum/box magazine, etc...).
- Barrel: Set whether or not this weapon has any barrel components (normally used in MK2 weapons for the default and heavy barrel).
- Grip: Set whether or not this weapon has any grip components.
- Scope: Set whether or not this weapon has scope components (holographic sights, iron sights, thermal scopes, etc...).
- Camo: Set whether or not this weapon has any camo components (AKA weapon livery).
- Tint: Set whether or not this weapon has tints.
- Flashlight: Set whether or not this weapon has any flashlight components.
- Varmod: Set whether or not this weapon has any varmod components (AKA Luxury Finish).

## Weapon information
- Name: The weapon name displayed in the in-game menu.
- Price: The price of the weapon.
- Hash: The hash of the weapon (type Uint32).

## Attachments
### Tints
If you weapon has tints, then the `<Tints>` element must be created, inside it a `<Tint Price="0">Tint Name</Tint>` is created for each tint, the `Price` attribute being the price of that tint and the content of the element the name of the tint that will be displayed in the in-game menu. 

Tints in GTA are managed with index numbers instead of hashes, so the `<Tint>` elements must be ordered according to their index number in GTA. You can check the already created files for normal and MK2 weapons to see the correct tint order.
### Muzzle, Flashlight, Clip, Scope, Barrel, Varmod, Grip
Here, inside the base element (that could be `<Muzzle>` or `<Scope>` whatever you're editing), you create a ` <Attachment Name="Name" Price="0">0</Attachment>` for each component. The `Name` attribute would be the name displayed in the in-game menu, the `Price` attribute is the price for that component and the content of the element would be the Hash (type Uint32) of that component.
### Camos
#### Colors
This would be the livery colors for the weapon liveries. If the weapon has livery components but the colors can't be changed, then you can leave the `<Colors>` element empty. 

If the weapon does have valid livery colors, then the process is pretty much the same as with the tints. Inside the `<Colors>` element you create a `<Color Price="0">Color Name</Color>` for each livery color, the `Price` attribute being the price of that color and the content of the element being the name displayed in the in-game menu. 

Like the tints, livery colors are managed by index numbers, so the livery colors must be added according to their corresponding index number. You can check the already created files for MK2 weapons if you wish to see the correct order for livery colors.
#### Styles
Here, inside the `<Styles>` element is where the actual liveries are added. You create a `<Style Name="Name" Price="0">0</Style>` for each livery, the `Name` attribute is the name displayed in the in-game menu, the `Price` attribute is the price of that livery and the content of the element is the Hash (type Uint32) of that livery.

## None elements
Let's say you purchased a suppressor but now you want to remove it, that's what the "none element" is for. It must be added for each component type where it's **possible to entirely remove attachments**, otherwise, you won't be able to remove attachments... at least not via Jacob's store. To add a none element you simply add `<Attachment Name="None" Price="0">4294967295</Attachment>` or `<Style Name="None" Price="0">4294967295</Style>` if it's for the liveries section. The `Name` attribute and the element's content must have those values, the `Price` attribute can be modified.

In some component types like the `<Clip>`, the none element is not valid since it's not possible to entirely remove the clip component. For the `<Scope>` the none element is valid on most weapons except snipers, snipers can't have their scope completely removed (I think), they use a default scope instead.

## Hashes
If you don't have the hashes for the components or the weapon, you must be wondering "How the fuck do I get the hashes?", that's simple, you can use [this calculator](https://wiki.altv.mp/wiki/Scripting:Joaat), the value you need is the Uint32 one. To get the hash you need at least the component/weapon name. Some examples of valid names are `WEAPON_KNIFE`, `WEAPON_MICROSMG`, `COMPONENT_AT_SCOPE_MACRO`, `COMPONENT_SMG_CLIP_02`.