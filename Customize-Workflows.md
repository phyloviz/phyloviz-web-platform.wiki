# Customize Workflows

The PHYLOViZ Web Platform provides the ability to customize workflows, allowing users to define and configure procedures tailored to their specific needs. Workflows are composed of tasks or steps that are executed sequentially, with outputs from one task serving as inputs for subsequent tasks. This section explains the different components of workflows and how they can be customized.

For more information on the documents used for workflows, check [Data Model - Workflow documents](https://github.com/bodybuilders-team/phyloviz-web-platform/wiki/Data-Model#workflow-documents). Knowledge of these is essential to understand how to configure them.

## Configuration

The platform allows administrators to easily configure workflows, enabling the definition of new tools and workflows. The API for the Compute Microservice focuses on validating initial parameters and launching workflows, while intrinsic behaviors and parameter validation are handled within the workflows themselves.

By providing configuration flexibility, the PHYLOViZ Web Platform enables users to customize and adapt workflows to meet their specific requirements efficiently.

Customization of workflows, whether adding, removing, or editing, requires configuring:
- Workflow templates - which tasks it executes, the commands to be ran in the tool of each task, and the arguments it receives.
- Tool templates - what is the docker image of the tool.
- Tools - certain tools themselves might need to be configured to appropriately integrate the workflows into the application. These tools are auxiliary tools whose purpose is to, not run algorithms, but to get the data to input in the algorithms or handle metadata of the application. For instance, in our implementation, the tool "downloader" has as its purpose to download files such as typing data from an S3 bucket into the workflow's docker volume, for the following tasks to use them as a local file.

Next we will enumerate the steps for each different case of customization, providing examples.

### Adding a new workflow

To add a new workflow, several steps are needed:

Workflow templates:
1. **Create a new workflow template**, give it a unique type, and provide name and description to better identify it among the other workflows.
2. **Add the input argument schema of the workflow to the template**, to filter badly formatted arguments from the get go in workflow creation. Specify the arguments and their types. These arguments are inputted directly into the command arguments of the tools, replacing the placeholders.
3. **Add all needed tasks to the template**, each with the appropriate tool (name from its tool template) and the command to execute in it. Each command might have several placeholders that are substituted by the input arguments during workflow creation. Remember to write what order they are supposed to run in, by placing the name of the task to run after in the "children" of the task to run before.

Tool templates:
1. **Create the tool templates for any new tools**, specifying the tool name, which is used in the tasks of the workflow template, and the docker image of the tool. This step might not be needed if all the tools exist already.

Tools:
1. **Ensure the tools do what you want**. Obviously, the tools themselves need to be able to understand the specified command arguments in the tasks and do their job as intended. Special care to auxiliary tools, which are also responsible for reading and writing the metadata of the resources. If desired, these tools should not only create the metadata for the resource, but also be able to specify its source in the metadata, such as the algorithm used.

**For example, if we want to add a new workflow that calculates not one, but two trees, each of a different algorithm, the following steps are necessary:**

Create the workflow template, add type, name, description and argument schema:
```
"type": "compute-two-trees",
"name": "Compute Two Trees",
"description": "Computes two trees from a single distance matrix, each with a different algorithm.",
"arguments": {
  "distanceMatrixId": { "type": "distanceMatrixId" },
  "datasetId": { "type": "datasetId" },
  "firstTreeAlgorithm": { "type": "string", "allowedValues": [(...)] },
  "secondTreeAlgorithm": { "type": "string", "allowedValues": [(...)]}
}
```
    
Add all needed tasks to the template:
* One task for downloading the distance matrix;
* Two tasks, one for each tree calculation, and using a different algorithm from the arguments (firstTreeAlgorithm and secondTreeAlgorithm);
* Two tasks, one for each tree, to upload the trees to S3 and create their metadata, which contains the algorithm used.
```
"tasks": [
      {
        "taskId": "downloadDistanceMatrix",
        "tool": "downloader",
        "action": {
          "command": "--project-id=${projectId} --dataset-id=${datasetId} --resource-id=${distanceMatrixId} --resource-type=distance-matrix  --workflow-id=${workflowId} --out=/phyloviz-web-platform/distance_matrix.txt"
        },
        "children": [
          "firstTreeCalculation"
        ]
      },
      {
        "taskId": "firstTreeCalculation",
        "tool": "phylolib",
        "action": {
          "command": "algorithm ${algorithm} --matrix=symmetric:/phyloviz-web-platform/distance_matrix.txt --out=newick:/phyloviz-web-platform/tree1.txt"
        },
        "children": [
          "secondTreeCalculation"
        ]
      },
      {
        "taskId": "secondTreeCalculation",
        "tool": "phylolib",
        "action": {
          "command": "algorithm ${algorithm} --matrix=symmetric:/phyloviz-web-platform/distance_matrix.txt --out=newick:/phyloviz-web-platform/tree2.txt"
        },
        "children": [
          "firstTreeUpload"
        ]
      },
      {
        "taskId": "firstTreeUpload",
        "tool": "uploader",
        "action": {
          "command": " --file-path=/phyloviz-web-platform/tree1.txt --project-id=${projectId} --dataset-id=${datasetId} --workflow-id=${workflowId} --resource-type=tree --source-type=algorithm-distance-matrix --algorithm=${firstTreeAlgorithm} --distance-matrix-id=${distanceMatrixId} --parameters={}"
        },
        "children": [
          "secondTreeUpload"
        ]
      },
      {
        "taskId": "secondTreeUpload",
        "tool": "uploader",
        "action": {
          "command": " --file-path=/phyloviz-web-platform/tree2.txt --project-id=${projectId} --dataset-id=${datasetId} --workflow-id=${workflowId} --resource-type=tree --source-type=algorithm-distance-matrix --algorithm=${secondTreeAlgorithm} --distance-matrix-id=${distanceMatrixId} --parameters={}"
        }
      }
    ]
```

If the tools you need to not exist, you need to create them and their tool templates.
If the tools you need do not do what you want, edit them.

In this example, the tools already existed. However, for the purpose of the explanation, let's say instead of using two different tasks of the tool "uploader", we used one single task. I would need to change the "uploader" tool to take double of every argument, and inside of it, handle those arguments for each of the different trees. If instead I used a custom tool that does the same, I'd need to create a tool template for it.

### Editing existing workflows

There are different possibilities of changes to be done to workflows.
Let's say there's a new algorithm for tree computation that you want to support.

If the library you are using has that algorithm and you already have a workflow that works on tree computation, if you built that workflow to generically work for any algorithm, you might only need to change the input argument schema to have that algorithm as an allowed value.

```
{
    "type": "compute-tree",
    "name": "Compute Tree",
    "description": "Computes a tree, given an existing distance matrix of the dataset and the tree calculation algorithm.",
    "arguments": {
      (...),
      "algorithm": {
        "type": "string",
        "allowed-values": [
          "goeburst",
          "edmonds",
          // Add new algorithm
        ]
      }
    },
```

If the version of the library you are using (e.g. phylolib) does not have that algorithm, you can't simply modify the argument schema to be accepting of that algorithm without making changes to what library you are using.

If there's a new version of the library you are using that has the algorithm, you only need to go to its tool template and change the docker image (if it changed).

If the algorithm only exists as part of another library, or you simply want to use another library, you must create the tool template for it, and change the existing workflow template to instead use the new library. If the new library ends up not having all algorithms of the other library, or is worse than it at performance, you can create a workflow dedicated to this new library while keeping the other one intact. This allows us to keep supporting all algorithms all the time.

### Removing workflows

The removal of a workflow simply involves deleting its workflow template.

### Synchronization with the frontend application

Configuring workflows not only involves changing the documents and tools, but also synchorinzing with the frontend application, which is who actually creates the workflows:

- Addition of new workflows: Operations and views should be implemented in the frontend to invoke the newly added workflows.
- Removing workflows: Operations and views for should be removed accordingly.
- Renaming of existing workflows: The frontend should reflect the updated names of workflows.
- Modification of input parameters: Views should be updated to accommodate changes in input parameters.
- Changes to tasks within workflows: No further action is required, as the tasks are modified within the workflow.