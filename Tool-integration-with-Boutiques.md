If you have a script that can be executed by the command line, any tool can be integrated into CBRAIN with Boutiques. The script will just need to take one or more inputs and produce one or more outputs.

### 1.1 [[How to integrate a tool in CBRAIN with Boutiques]]

1. Containerize your tool, with Docker or Singularity.
    - For Docker see here: https://docker-curriculum.com/#dockerfile
    - For Singularity/Apptnair see here: https://sylabs.io/guides/3.0/user-guide/, https://apptainer.org/user-docs/master/definition_files.html#best-practices-for-build-recipes (not sure if it is the better link. )

2. Write a boutique descriptor for your tool. See here:
    - Install Boutiques: https://github.com/boutiques/boutiques
    - Write a Boutiques descriptor for your tool. Boutiques allow you to describe your tool in a JSON file.
    - See step 1 here: https://nbviewer.org/github/boutiques/tutorial/blob/master/notebooks/boutiques-tutorial.ipynb
    - use bosh validate to validate your descriptor.

3. Test your descriptor in CBRAIN with the BoutiquesDescriptorMakerTool.

4. You can also overwrite some methods in CBRAIN by writing module (For Example --> https://github.com/aces/cbrain/blob/master/BrainPortal/lib/boutiques_file_name_matcher.rb).

Usefull link: (Pierre presentation)[https://prioux.github.io/new-boutiques-presentation/#/title]