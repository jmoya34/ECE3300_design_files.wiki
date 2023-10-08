# Troubleshooting tips
1. Always check your code for syntax errors (**the red squiggly lines!**)
2. If you don't have any squiggly lines, then look out for blue highlighting in your code, hover your mouse over it, and read the error.
3. Next, check the **Messages** category located at the bottom of Vivado. If the tab is missing, go to the top of Vivado and re-open the tab by clicking Window > Messages.
    * Make sure to check the boxes to display **Errors** and **Critical warnings**.
    * **Read and resolve any errors/messages from top-to-bottom**. Higher messages usually describe the root of your problems, while lower messages are byproducts of your errors. If a message doesn't seem to be informative, then read the next one below.
    * **Read the right category**. If you are simulating and you are getting simulation errors, then scroll down to the Simulation section. This also means you can ignore any messages in the Synthesis and Implementation sections; synthesis and implementation are not run if you are only simulating.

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