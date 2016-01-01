The purpose of this module is to transform modules packages to the Virto Commerce App Store products.
The module should be installed to the Virto Commerce App Store manager. 
See: [How to add a module to the Virto Commerce manager?](https://github.com/VirtoCommerce/vc-internal/wiki/How-to-add-a-module-to-the-Virto-Commerce-manager%3F)
### There are several steps to transform modules packages to the Virto Commerce App Store catalog products:
1. Upload modules packages to the packages folder. The packages folder path is configured in the "Packages folder" property of "App Store import" settings. By default the path is "~/App_Data/ModulesPackages".
2. Go to the Catalog module of Virto Commerce App Store manager.
3. Be sure that the app Catalog contains a Category for the newest modules. The Category has special Code. The code is configured in the "Category code" property of "App Store import" settings. By default the Code is "NewModules".
4. In order to transform modules packages to the Virto Commerce App Store products click on the "Import" toolbar command.
5. In the opened blade, select "App Store import".

### Rules of transform a module package to a product:
1. Product SKU is the id in "module.manifest" file.
1. Product Name is the title in "module.manifest" file.
1. Product "Store visible" is false.
1. Product "Can be purchased" is false.
1. Product variation:
    1. Variation SKU is the id plus the version in "module.manifest" file.
    1. Variation Name is the title plus the version in "module.manifest" file.
    1. Variation Asset is the module package.
    1. Variation property ReleaseDate is the current publishing date.
    1. Variation property ReleaseVersion is the version in "module.manifest" file.
    1. Variation property Compatibility is the platformVersion in "module.manifest" file.
    1. Variation property Description is the description in "module.manifest" file.
    1. Variation property ReleaseNote is the releaseNotes in "module.manifest" file.

### Rules of creating product from a module package:
1. If product does not exist in the Catalog, then it will be created in "NewModules" category.
2. If product exists in the Catalog, then it will be updated by adding new variation.
3. If product exists in the Catalog and has the same variation version, then it will be skipped.