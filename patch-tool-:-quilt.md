# Introduction
if you want to modify code for open-source, we suggest use "patch",
the Quilt tool can help you manages a series of patches by keeping track of the changes each of them makes.

# quilt command
* `quilt applied` / `quilt unapplied`  
  Print a list of applied / unapplied patches  
* `quilt series`  
  Print the names of all patches in the series file.  
* `quilt push`  
  Apply patch(es) from the series file.  
  `-a`  apply all patches  
* `quilt pop`  
  Remove patch(es) from the stack of applied patches.  
  `-a`  Remove all patches
* `quilt top`  
  Print current applied patch  
  [[pic/quilt-stack.png]]  
* `quilt diff [-P patch] [file]`  
  Produces a diff of the specified file(s) in the topmost or specified patch.  
* `quilt file [-v] [-a] [-l] [patch]`  
  Print the list of files that the topmost or specified patch changes.  
  * **-a** List all files in all applied patches.  
  * **-l** Add patch name to output.   
  * **-v** Verbose, more user friendly output. 
* `quilt new xxxxx.patch`  
  Create a _new patch_ with the specified file name, and insert it after the **topmost patch**.  
* `quilt add [-P patch] file1 file2 file3  ....`  
  Add one or more files to the topmost or named patch.  
* `quilt refresh [patch]`  
  Refreshes the specified patch, or the topmost patch by default.

# quilt use case  
### Add new patch for a component  
1. Change directory to the component you want to modify (work directory)  
1. Create a new patch  
   ```
   $> quilt new patch_name.patch
   ```  
1. Add name of the files you want to modify.  
   ```
   $> quilt add xxxx.c xxxx.h
   ```  
   tips: if you not sure which files you want to change,  you can use the following command to add all files.
   ```
   $> find . -type f | grep -v "\/.pc\/" | grep -v "\/patches\/" | xargs quilt add
   ```
1. Make code change  
1. Refresh the patch  
   ```
   $> quilt refresh
   ```
1. copy the patch file to recipe directory, and add to SRC_URI in the recipe (.bb) file.  
### Update patch file that already exist.
1. Change directory to the component you want to modify (work directory)  
1. Check all files change for each patch.  
   ```
   $> quilt file -val
   ```
1. Move  topmost point to the patch you want to update.
   `$> quilt pop`  or `$> quilt push`  
1. Check the topmost patch is you want to update  
   ```
   $> quilt top
   ```
1. Make the code change  
1. Refresh the patch  
   ```
   $> quilt refresh
   ```
1. Applied the rest of patches, make sure no conflict  
   ```
   $> quilt push -a
   ```
1. Replace the new patch.  

# Reference
* [Managing Your Patches With quilt](https://www.linuxtopia.org/online_books/linux_kernel/kernel_configuration/apas02.html)  
* [Linux之旅(1): diff, patch和quilt （下）](http://www.fmddlmyy.cn/text28.html)  
* [How To Survive With Many Patches](https://users.suse.com/~agruen/quilt.pdf)  