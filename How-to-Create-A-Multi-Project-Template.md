In this article, I will show you how to create a new multi-project template with SideWaffle Creator. This article assumes that you have the following installed on your machine:
* [Visual Studio 2017 (15.3 or later)](https://www.visualstudio.com/downloads/) with the Visual Studio Extensibility component
* [SideWaffle Creator 2017](https://marketplace.visualstudio.com/items?itemName=Sayed-Ibrahim-Hashimi.SidewaffleCreator2017).

## Step-by-Step Video

Below is a ten minute video that showing the steps we will be covering in this article. If you missed anything in the video you can find step-by-step instructions below.

[![How to Create Project Templates for Visual Studio 2017 using SideWaffle Creator 2017 - https://youtu.be/g6az_N95dVM?[t=5m19s](https://raw.github.com/wiki/ligershark/side-waffle/images/sw-proj-temp-video-icon.png)](hhttps://youtu.be/g6az_N95dVM?t=5m19s)

## Step-by-Step Instructions
### 1. Create a template pack with your first project
To get started, we first need to create a template pack containing a single project. For the purposes of this article, I'm going to use the template pack I created in the article [How to Create A Project Template](https://github.com/ligershark/sidewafflev2/wiki/How-to-Create-A-Project-Template).

### 2. Add a second project to the solution
Now that we have verified our template is working, we need to create a second project within the solution. Right click on the solution, and select the New Project... option under the New submenu.

![Add new project to the solution](https://s22.postimg.cc/6cch7q29t/Step2-_Add_New_Project.png)

For this article, I am going to select one of the unit test project templates. For the name I will be using Demo.Console.Tests.

### 3. Add a reference to your first project

To do this right click on the Test project you just added, select the Reference... option under the Add submenu. In the dialog that opens, select the Projects node on the left side, mark the checkbox beside the HelloGitHub project, and click the OK button.

![Add project reference to your first project](https://s22.postimg.cc/7357db9q9/Step3-_Add_Reference_To_First_Project.png)

### 4. Move the .template.config folder up a level

Right click on your HelloGitHub project and select the Open Folder in File Explorer option.

![Select Open folder in File Explorer](https://s22.postimg.cc/ej4gz4kkx/Step4-_Open_Current_Folder.png)

If you'll remember from the [How to Create A Project Template](https://github.com/ligershark/sidewafflev2/wiki/How-to-Create-A-Project-Template) article when we right clicked on our project and selected Create Template... it created the .template.config folder. This folder is essentially the root of the template so if you want to support multiple projects the folder needs to be moved up a level so it can see the other projects.

![Cut .template.config folder from current folder](https://s22.postimg.cc/t2bm0k8kx/Step4-_Cut_Template_Config_Folder.png)

The screenshot above shows I cut the .template.config folder from within the HelloGitHub project folder.

![Paste .template.config folder into current folder](https://s22.postimg.cc/y0z4f5wz5/Step4-_Paste_Template_Config_Folder.png)

The screenshot above shows I pasted it into the solution folder.

### 5. Update template.json to recognize your second project

We now need to update the template.json file so it can recognize both projects. Because we moved the .template.config folder we can no longer see it in Visual Studio if we click the Show All Files button. The easiest way to load the template.json file in Visual Studio so we can edit it is to drag it from your Windows Explorer into your Visual Studio editor window.

In order to recognize our new projects we need to update 2 things in this file. First, we need to update the guids array and second we need to update the primaryOutputs array. Each project has a guid in it's csproj file to identify itself. To get that guid, right click on the Demo.Console.Tests project and select the Unload Project option from the list.

![Select the Unload Project option](https://s22.postimg.cc/wlxjqgqr5/Step5-_Unload_Project.png)

Next, right click on the project again and select the Edit Demo.Console.Tests.csproj option from the list.

![Select the Edit Demo.Console.Tests.csproj option](https://s22.postimg.cc/492200cqp/Step5-_Edit_Csproj_File.png)

In the csproj file that opens copy the value from the ProjectGuid tag. Now that we have our guid, we need to switch back to the template.json file and add it to our guids array.

> **Troubleshooting Note:**
> 1. In some cases the guid array will be empty. If this happens to you then you will need to also grab the guid from the HelloGitHub csproj file as well.
> 2. In some cases the your projects may not have a ProjectGuid tag. If this happens then you will need to add the tag inside the PropertyGroup tag. To generate a guid for you new tag, click on Create GUID under the Tools menu. When the Create GUID dialog opens, select the Registry Format option. A new guid has already been generated for you, so we can now click the Copy button and close the dialog.

The last thing we need to do is update our primaryOutputs array. To do this, copy the object for the HelloGitHub project. Add a comma after the closing brace for the object, then paste the object on the following line. In the object you just created, update project name to match your test project.

Since we move the location of the .template.config folder up a directory we now have to update the paths to match. To do this, simply type the name of the project followed by an escaped backslash at the begging of the path value. I've included my template.json file below so you can see what the file should look like when you're done.
 
```json
{
  "author": "LigerShark",
  "classifications": [],
  "description": "template description",
  "name": "HelloGitHub Project Template",
  "defaultName": "HelloGitHub",
  "identity": "Demo.HelloGitHub.CSharp",
  "groupIdentity": "Demo.HelloGitHub",
  "tags": {
    "language": "C#",
    "type": "project"
  },
  "shortName": "HelloGitHub",
  "sourceName": "HelloGitHub",
  "guids": [
    "{F45DEC9C-A6B0-43FC-AB08-B7A6F42CE658}",
    "{849F86CF-8182-48F9-BA2B-AF1E0BFC814B}"
  ],
  "primaryOutputs": [
    {
      "path": "HelloGithub\\HelloGitHub.csproj"
    },
    {
      "path": "Demo.Console.Tests\\Demo.Console.Tests.csproj"
    }
  ]
}
```

### 6. Test your template

In the last step I mentioned that we can test our template using the Ctrl + F5 shortcut. Go ahead and press those keys to launch the Visual Studio 2017 Experiemental Instance.

Once the experimental instance has finished loading, go to the File menu and select the Project option under the New submenu. This will open the New Project dialog.

![Select New Project from the File Menu](https://s9.postimg.cc/6las2v5rz/Step6-_Create_Project_From_Template.png)

If you've been following these instructions exactly you should now see your template under the Visual C#\Console nodes. As you can see the template name that shows up on the right hand side pulled from the Display name we entered in Step 2. The project name at the bottom of the dialog was also pulled from the data we entered in Step 2. In this case in came from the value we entered for Default project name.

Now let us name our project, you can accept the defaults if you like. Mine defaulted to HelloGitHub1, I am going to use that name and click the OK button. 

![Select and Name Your New Template](https://s9.postimg.cc/q35fitxkv/Step6-_Select_Project_Template.png)

If you did everything correctly thus far you projects should be created. You should see your custom project, your custom test project, and any files it contained as part of your new project.

The last thing we want to do is build the project and make sure it runs correctly. If it does then you are all set. You've created your first project template with SideWaffle Creator 2017.

## Notes from the Development Team

If you have any trouble following the instructions found in this article or are unsure about something in your project please create an issue and we will be happy to assist you with your project.

## Additional Resources
* [How to Create Templates](https://aka.ms/dotnetnew-create-templates)
* [Template Engine repository](https://github.com/dotnet/templating/)
* [Template Engine samples repository](https://github.com/dotnet/dotnet-template-samples/)
* [Template Engine Wiki](https://github.com/dotnet/templating/wiki)
* [SideWaffle Creator 2017 code](https://github.com/ligershark/sidewafflev2)
  * Note: This may move into the main [SideWaffle repository](https://github.com/ligershark/side-waffle)