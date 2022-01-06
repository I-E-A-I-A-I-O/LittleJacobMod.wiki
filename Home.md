# Weapon folders 
In these folders all the weapon files are stored, shotguns go in the shotgun folder, rifles in the rifles folder, and so on... They will be structured in the same way in the in-game menu, so if you add a shotgun in the rifles folder, then that shotgun will show up in the rifles submenu in-game as well.

![](https://i.imgur.com/Fjvyrbx.png)

MK2 and normal weapons are added in the same submenus in-game, the only difference is that MK2 weapons are added after the normal weapons, so they are at the bottom of the list.

# Weapon file structure
```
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
    <Flashlight>
      <Attachment Name="None" Price="199">4294967295</Attachment>
      <Attachment Name="Name" Price="7000">0</Attachment>
    </Flashlight>
  </Attachments>
</Weapon>
```

## Flags
Flags are used to inform the script which components are valid for this weapon.
- Muzzle: Set whether or not this weapon has any muzzle attachments (suppressor, flat muzzle brake, etc...)
- Clip: Set whether or not this weapon has any clip components (extended clip, drum/box magazine, etc...)
- Barrel: Set whether or not this weapon has any barrel components (normally used in MK2 weapons for the default and heavy barrel)
- Grip: Set whether or not this weapon has any grip components
- Scope: Set whether or not this weapon has scope components (holographic sights, iron sights, thermal scopes, etc...)
- Camo: Set whether or not this weapon has any camo components (AKA weapon livery)
- Tint: Set whether or not this weapon has tints
- Flashlight: Set whether or not this weapon has any flashlight components
- Varmod: Set whether or not this weapon has any varmod components (AKA Luxury Finish)

## Weapon information
- Name: The name of the weapon, this will be used in the in-game menu
- Price: The price of the weapon
- Hash: The hash of the weapon (type Uint32)

##