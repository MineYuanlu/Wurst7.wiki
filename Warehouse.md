# Warehouse
> A feature that can automatically organize your warehouse (all required containers)

## Use outline
- `.warehouse new [name]` Create a warehouse configuration  
- `.warehouse load <name>` Load a warehouse configuration  
- `.warehouse save [name]` Save a warehouse configuration  
- `.warehouse markmode <type> [priority] [maxAmountMode] [maxAmount]` Go into marking mode  
- `.warehouse run` Start or stop moving items  
- `.warehouse summary` Displays the current warehouse summary  
- `.warehouse where` Displays which container has items similar to hand item  
> See below for a detailed explanation of each command.

## Configuration Method

1. First, we need to create a new blank configuration  
	`.warehouse new <name>` or `.warehouse new`  
	Both commands can be used, but I prefer the first one because it specifies the configuration name and does not need to be specified when saving.  

***

2. Next, we need to mark the container, which is the most important step.  
	`.warehouse markmode <type> [priority] [maxAmountMode] [maxAmount]` or
	`.warehouse sign <type> [priority] [maxAmountMode] [maxAmount]`
	> **type** - Type of container: produce**(I)**/storage**(O)**/other**(T)**  
	> **priority** - Container priority _(The higher the number, the higher the priority. def:0)_  
	> **maxAmountMode**- Limit quantity type: all/itemList/countList/outputList  
	> **maxAmount** - Limit quantity

	**[How to use "sign" mode](#how-to-use-sign-mode)**
	
***

3. Now that you have finished configuring the warehouse, you need to save it on your hard disk.  
	`.warehouse save` or `.warehouse save <name>`  
	If you want to use the default name (the name when loading or new), please use the previous command. If you do not specify a name when creating or want to save as another name, please use the latter command  
	
***

4. You can use the summary command to display the general configuration of the warehouse  
	`.warehouse summary`  
	You will see that the container is marked with wireframes of different colors (just like ChestEsp)  
	
***

So far, you have completed the basic configuration of the warehouse. You can also directly modify the configuration file to achieve advanced configuration (the format is JSON, remember to reload with the load command)

## Usage Method

1. First, you need to load a configuration file  
	`.warehouse load <name>`  
	
***

2. Now, you can start officially running!  
	`.warehouse run`  
	Remember: if you find an exception (such as pathfinding exception) when running, remember to execute this command again to stop running.  
	**[demonstration](https://youtu.be/d8y8yaoK5rc)**
	
***

3. In addition to running, you can also use the where command to see which container your hand-held items are stored in  
	`.warehouse where`  
	> The corresponding container will be identified by a flashing frame line  
	
***



## How to use "sign" mode
Put items in the box, and then enter the sign mode. Right click the box to mark.  
"Sign" will automatically scan the contents of the container  


**[Use method of sign command: demonstration of input and output types](https://youtu.be/L7Gkd4oTnlY)**

There are three container types: production, storage, and other.  
**Product**: as an input container, it should contain some unclassified items or products of some machines. Items will be taken out of such containers during sorting.  
> **maxAmountMode**: (default: all)  
> - **All**: all types of items will be taken from the container, ignoring the existence of the item list.  
> - **Itemlist**: take items according to the item list at the time of marking. Items not on the list will be ignored.  
> - **Countlist**: similar to itemlist, but amount is specified independently.  
> - **Outputlist**: Automatically calculate the list of items taken according to the list of all storage containers (the quantity will not be calculated)
>
>**maxAmount**: Amount (default: 0)  
> It takes effect when the IO type is all or itemlist. Its function is to limit the fetching quantity  
> - **Positive number**: for any item, a specified number of items will be left in the container when taking it  
> - **Zero**: take it all  
> - **Negative number**: similar to positive number, but specifies the number of groups of items  

**Storage**: as an output container, the corresponding items will be put into these containers according to the limit during sorting.  
> **maxAmountMode**: (default: itemlist)  
> - **Itemlist**: store according to the item list at the time of marking.  
> - **Countlist**: similar to itemlist, but amount is specified independently.  
>
>**maxAmount**: Amount (default: 0)  
> It takes effect when the IO type is itemlist. Its function is to limit the storage quantity  
> - **Positive number**: each item can be stored in the specified quantity at most  
> - **Zero**: not stored (meaningless)  
> - **Negative number**: similar to positive number, but specifies the number of groups of items  

**Other**: when you have some items that do not belong to any output container (including those brought before startup and extracted from the input container), these items will be put into this kind of box.  
> No maxAmountMode and maxAmount setting  