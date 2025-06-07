On this page you will learn how you can setup this API locally on your computer.

***

## Requirements
- NodeJS v12+
- All the compilers you want to use

***

## Downloading and Installing
1. Download the latest release and unpack it
2. Open up Command Prompt and navigate to the folder where you unpacked CodeXX
3. Run `npm install` to install all the necessary packages.
4. Run `npm run build` which will compile the necessary files
5. Configure the API
6. To start up the API run `npm start` 



## Configuring
In this section the different configuration options will be explained

- `version` - This is the version of the configuration file. You should never change it unless you really know what you are doing!
- `useParallelCodeRunning` - When set to *true* the API will execute the program with different inputs in the same time. Setting it to *false* means that the different inputs will get runned one after another in order.
- `instructions` - This contains a list of the languages you want to support along other required information about them.
  - `language` - The ID of the language which will be used during compilation and execution.
  - `compileCodeCommand` - The terminal command which will be used along the compilation arguments.
  - `compilationArgs` - An array of compilation arguments which should be attached to the compilation command.
  - `executeCodeCommand` - The command that should be used for executing the compiled code.
  - `executionArgs` - The arguments used along the execution command.
  - `outputExt` - The extension of the outputted file.
  - `compilerInfoCommand` - The command that can be used to access information about the compiler both to confirm the compilers availability and for debug information.

