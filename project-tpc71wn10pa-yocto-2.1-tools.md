[Back to project tpc71wn10pa]()

## Yocto Tools

0. Done for "Host setup", "Fetch source from github", and "Configure working directory" sections in Quick Start. 

1. Set up environment variables
   ```
     $ cd build/yocto
     $ source setup-environment build.imx6dltpc71wn10pa
   ```

2. Bitbake
   
   - list versions

   ```
     $ bitbake -s
   ```

   - Build images

   ```
     $ bitbake fsl-image-qt5 
       or 
     $ bitbake core-image-minimal
   ```

3. devtool

   - Modify package source and create patches. 

     1. Create current source into workspace

        ```
          $ devtool modify u-boot-imx
          $ cd workspace/sources/u-boot-imx

          # Done some modification...
       
          $ cd -                         # back to build.imx6dltpc71wn10pa
          $ bitbake u-boot-imx           # test build for modification

        ```

     2. After modify source in `u-boot-imx`, run git add and commit for branch `devtool`. 

        ```
          $ git add .; git commit . -m "add some comment here..."; 
        ```
     3. Update recipe to layer foler. 
     
        ```
          $ yocto-layer create test 12                          # create a test layer

          New layer created in meta-test.

          Don't forget to add it to your BBLAYERS (for details see meta-test/README).

          $ devtool update-recipe -a meta-test u-boot-imx      # all patches will be located in meta-test
        ```


