### How to compile
#### git clone
```
git clone github@github.com:tgckpg/wenku10.git
git submodule init
git submodule update
```
- Sign the assembly first, for all project, follow the steps below:
  1. Right click project properties -> Signing -> Uncheck signing
  2. Under project -> expand the [Properties] group -> Edit AssemblyInfo.cs
  3. Remove the `, PublicKey...` suffix inside `IntenalsVisibleTo`
  4. Compile the project
  5. Once the project is compiled and the dll is present. Enable the signing again
  6. Generate the publickey and put it after `InternalsVisibleTo`

- For [libtranslate](https://github.com/tgckpg/libtranslate), you need to generate the code before compiling
