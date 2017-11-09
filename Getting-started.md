## Papyrus

### Extracting the ePub to a `StorageFolder`

An ePub file is really just a ZIP file with a fancy extension. You can extract it just as you would a ZIP file.

```C#

var targetFolder = await ApplicationData.Current.LocalFolder.CreateFolderAsync("Dawn of Wonder - Jonathan Renshaw");

using (var stream = await ePubFile.OpenStreamForReadAsync())
{
  var archive = new ZipArchive(stream);
  archive.ExtractToDirectory(targetFolder.Path);
}

```

### Creating the Papyrus eBook

You'll need to create the eBook, handing it the `StorageFolder` to which you extracted the ePub.

```C#

var eBook = new EBook(targetFolder);

```

### Initializing the eBook

When you initialize the eBook it will get all the properties of the ePub (e.g. the title, author, etc.)

```C#

await eBook.InitializeAsync();

```

## Papyrus.HtmlParser