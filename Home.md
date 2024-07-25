The .NET MAUI `ContentView` allows one to build custom controls and customize the appearance by setting the `ControlTemplate`.

https://learn.microsoft.com/en-us/dotnet/maui/user-interface/controls/contentview?view=net-maui-8.0#customize-appearance-with-a-controltemplate

To demonstrate, one can create a new `MauiControl` that can change it's appearance from `Label`, `Button` to `Entry`. If we declare the `Appearance` as a `BindableProperty` with can bind `Content.ControlTemplate` to it and through a `IValueConverter` lookup the matching `ControlTemplate` from the `ResourceDictionary`.

Here are the mappings:

 - `<Label />` is equivalent to:
   - `<local:MauiControl Appearance="label" />`
   - `<local:MauiControl Style="{StaticResource MauiControlLabel}" />`

 - `<Button />` is equivalent to:
   - `<local:MauiControl Appearance="button" />`
   - `<local:MauiControl Style="{StaticResource MauiControlButton}" />`

 - `<Entry/>` is equivalent to:
   - `<local:MauiControl Appearance="entry" />`
   - `<local:MauiControl Style="{StaticResource MauiControlEntry}" />`

 - `<Editor/>` is equivalent to:
   - `<local:MauiControl Appearance="editor" />`
   - `<local:MauiControl Style="{StaticResource MauiControlEditor}" />`
