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