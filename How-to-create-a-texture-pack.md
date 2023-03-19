## How to setup

In order to set up your texture pack, you can use the sample structure from this repo
https://github.com/dannegm/BlockEntities/tree/main/assets/texturepack

As you can see, you will need the following scructure

```tree
.
├── assets
│   ├── blockentities
│   │   ├── models
│   │   │   └── item/
│   │   └── textures
│   │       └── block/
│   └── minecraft
│       └── models
│           └── item
│               └── stone.json
├── pack.mcmeta
└── pack.png
```

As you can notice, there is a `stone.json` file, this will be the block that we going to work with it in order to create our custom block. This is because, we are going to add the `custom_model_data` field to this block.

## Creating new block

As previous step, you will need to create a texture of 16x16 pixels that will be the appareance of your block. Save this texture inside the `assets/blockentities/textures/block` folder. ex:

```tree
.
└── assets
    └── blockentities
        └── textures
            └── block
                └── myblock.png
```

Then, you need to create a new `JSON` file with the same name of your texture into the `assets/blockentities/models/item` folder, ex:

```tree
.
└── assets
    └── blockentities
        └── models
            └── item
                └── myblock.json
```

So, you must to have similar folder structure to:

```tree
.
├── BlockEntitiesTexturePack.zip
├── assets
│   ├── blockentities
│   │   ├── models
│   │   │   └── item
│   │   │       └── myblock.json
│   │   └── textures
│   │       └── block
│   │           └── myblock.png
│   └── minecraft
│       └── models
│           └── item
│               └── stone.json
├── pack.mcmeta
└── pack.png
```

Into you new file, you will need to set the following content:

```json
{
    "parent": "minecraft:block/cube_all",
    "textures": {
        "all": "blockentities:block/myblock"
    }
}
```

Let's explain this:

- `"parent": "minecraft:block/cube_all"` is the base minecraft cube that will set us the given texture for all the sides of the cube, usefull if you don't any experience creating custom textures.
- `"blockentities:block/myblock"` is the path of the given texture where, `blockentities` is the folder namesspace and our root texture folder, `block` is the folder where the texture is located insde `assets/blockentities/textures` and `myblock` is the name of the desired texture.

> If you have some more experience creating textures or using [BlockBench](https://www.blockbench.net/), you can try to creating more complex and amazing things 😄 

## Register new block

## Creating zip file

## Hosting texturepack

## Configure your server


[Download Sample TexturePack](https://github.com/dannegm/BlockEntities/raw/main/assets/texturepack/BlockEntitiesTexturePack.zip)