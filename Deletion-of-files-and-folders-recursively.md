My task was the implementation of a file up- and download service. This had to deal with a large number of files, so I have decided to create a new subfolder in an hourly basis within a designated upload folder to avoid having too many files in one big folder. Of course we need a smart garbage collector as well, to remove old files. This had to run periodically in the background. The requirements were:

* Another application creates a new subfolder with a name like this: 20200330_11. The name suggests the containing files were created between 2020-03-30 11:00:00 and 11:59:59. The upload service uses always the current subfolder, the previously created can be deleted.

* All files older than 1 hour must be deleted.

* Empty subfolders have to be removed. The current subfolder mustn’t be removed, because the writing party may just store a new file in the current subfolder. With this easy rule, the writing process did not have to be synchronized with the garbage collector.

The solution was simple with `Files.walk()`. This goes through the whole file tree and returns files and directories as a stream. Just perfect!

```java
public void cleanupOldFilesAndFolders()
{
    try (Took took = new Took(false))
    {
        File targetDir = new File(this.fileUploadFolder);

        Date oldestAllowedFileDate = DateUtils.addHours(new Date(), -1);
        SimpleDateFormat sdf = new SimpleDateFormat("yyyy-MM-dd HH:mm:ss");
        log.debug(String.format("Cleaning up the upload folder. Removing files and folders older than %s", sdf.format(oldestAllowedFileDate)));

        Files.walk(Paths.get(this.fileUploadFolder))
                .sorted(Comparator.reverseOrder())
                .map(Path::toFile)
                .filter(i -> i.compareTo(targetDir) != 0)
                .filter(i -> canBeDeleted(i, oldestAllowedFileDate) )
                .forEach(i -> {
                    log.debug(String.format("Removing %s (%s)", i.toString(), sdf.format(new Date(i.lastModified()))));
                    i.delete();
                });

        log.debug(String.format("Cleaning up the upload folder took %d ms.", took.getDuration()));
    }
    catch (IOException e)
    {
        log.error(StackTracer.toString(e));
    }
}


private static boolean canBeDeleted(File file, Date oldestAllowedFileDate)
{
    if (file.isFile())
    {
        return new Date(file.lastModified()).before(oldestAllowedFileDate);
    }
    else
    {
        String dirName = file.getName();
        try
        {
            Date dirDateFromName = DateUtils.addHours(SUBFOLDER_PATTERN.parse(dirName), 1);
            return dirDateFromName.before(oldestAllowedFileDate);
        }
        catch (ParseException e)
        {
            // just do nothing, the folder can be deleted
        }

        return true;
    }
}
```