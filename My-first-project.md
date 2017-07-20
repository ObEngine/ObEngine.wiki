Now you have ÖbEngine working, it's time to create your very first project !

# Using the Toolkit to create a Workspace

The ÖbEngine's toolkit is a little utility to help managing ÖbEngine's projects / elements, we will use it here to create our first project.

First of all, to start the Toolkit, open a terminal (or cmd on Windows), go to the folder where the ÖbEngine executable with your terminal and type the following command : 
- On Windows : `ObEngine.exe -mode toolkit`
- On Linux : `./ObEngine -mode toolkit`

It will open a little graphical console window looking like that : 

![Toolkit](https://raw.githubusercontent.com/Sygmei/ObWiki/master/Toolkit/toolkit.PNG)

Click on the input textbox (at the bottom) and type the following command : 

`workspace create MyFirstProject`

![CreateWorkspace](https://raw.githubusercontent.com/Sygmei/ObWiki/master/Toolkit/newworkspace.PNG)

If everything went fine, it should display the following text : 

`Workspace 'MyFirstProject' has been successfully created`

Now you created your Project it's time to tell the engine you want to work on it using this command : 

`workspace use MyFirstProject`

Once again, it should display the following success message : 

`Workspace 'MyFirstProject' has been successfully mounted`

![UseWorkspace](https://raw.githubusercontent.com/Sygmei/ObWiki/master/Toolkit/useworkspace.PNG)

That's all, you now have a working project :) 

You can quit the Toolkit using the closing button on the top right or using the "exit" command.

If you need more details on the Toolkit and how it works, you can check this : [Toolkit Guide](https://github.com/Sygmei/ObEngine/wiki/The-Toolkit)

On the next guide we will see how to create your first map on this project : [My first map](https://github.com/Sygmei/ObEngine/wiki/My-first-map)
