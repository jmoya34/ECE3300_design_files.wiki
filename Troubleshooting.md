# Troubleshooting tips
* Always check the **Messages** category located at the bottom of Vivado. If the tab is missing, go to the top of Vivado and re-open the tab by clicking Window > Messages.
  * Read and resolve any errors/messages from top-to-bottom. Higher messages usually describe the root of your problems, while lower messages are byproducts of your errors.

***

***

# Error index

### Module <module_name> not found while processing module instance
Examples:

Possible solutions:
* **Check that your names are correct**; in this example, I was accidentally instantiating a module called `upcounter_hex` when I should have been instantiating `uch`.
* **Make sure to assign parameters properly**;

***

### Error: Ordered port connections cannot be mixed with named port connections
Examples:

Possible solutions:
* Make sure you don’t have extra commas; the last line when instantiating a module should not have a comma at the end: