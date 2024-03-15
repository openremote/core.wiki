Groovy Rules are written in Groovy, a programming language that can seamlessly work together with Java. These rules are capable of performing any task that OpenRemote allows rules to do and are intended for scenarios too complex to be defined by [[When-Then Rules|User-Guide:-Use WHEN-THEN Rules]] or [[Flow Rules|User-Guide:-Use Flow Rules]]. Users with programming experience may prefer to write rules in Groovy, regardless of their complexity.

Groovy Rules can be created in the technical manager and have to be written manually. The following sections give more information on how to create your own Groovy Rules.

# How do Groovy Rules work?

Groovy Rules work using a Groovy scripting engine. Rules are parsed and various objects are bound. The rules are subsequently registered, ordered from top to bottom within a ruleset.

List of objects:

* `LOG` provides basic logging functionality using `java.util.logging.Logger`

* `rules` provides access to the ruleset. This is how individual rules are added to the ruleset. [Relevant class in source](https://github.com/openremote/openremote/blob/master/manager/src/main/java/org/openremote/manager/rules/RulesBuilder.java)

* `assets` provides access to relevant assets. [Relevant class in source](https://github.com/openremote/openremote/blob/master/model/src/main/java/org/openremote/model/rules/Assets.java)

* `users` provides access to relevant users. [Relevant class in source](https://github.com/openremote/openremote/blob/master/model/src/main/java/org/openremote/model/rules/Users.java)

* `notifications` provides the ability to send notifications. [Relevant class in source](https://github.com/openremote/openremote/blob/master/manager/src/main/java/org/openremote/manager/rules/facade/NotificationsFacade.java)


# Example Groovy Rules
In this section you can find code templates and corresponding examples on how to use Groovy Rules.

## Groovy Rule templates:
* [Group Control Rule](https://github.com/openremote/openremote/blob/master/test/src/test/resources/org/openremote/test/rules/ChildAssetControl.groovy)

## Example: Group Control
![OpenRemote groovy group control example image](https://github.com/igorrutka/Wiki-Writing/assets/107846439/bde44aaa-899e-4460-b7d8-d8718e4d140a)
_Example: Group Control. The asset group along with the attributes and configuration items used in this example._

This example demonstrates how to control multiple lights simultaneously. We will use a generic `Thing Asset` for demonstration purposes but you can replace it with your own asset type. If you already have an asset group with `Rule state` configuration, you can skip steps 1-3.

1. Create asset:
   * Go to the `Assets` page and click the `+` icon
   * Select the `Thing Asset` and name it **Lights Controller**
   * Click `ADD` to create the asset

2. Create on/off attribute with rule state:
   * Select the **Lights Controller** asset and click on `MODIFY`
   * Click on `+ ADD ATTRIBUTE`
   * Create an attribute with:
      * Type: `Custom attribute`
      * Name: `onOff`
      * Value type: `Boolean`
   * Click `ADD`
   * Click on the `>` icon of the newly created `onOff` attribute and click on `+ ADD CONFIGURATION ITEMS`
   * Select `Rule state` and click `ADD`
   * Click `SAVE` to save the changes
   * Create 2 additional assets by clicking the `❐` copy icon, name the assets **Light 1** and **Light 2**
   * Click on `VIEW` to return to the asset view
   

3. Create asset group:
   * Select **Light 1** and **Light 2** from the assets list, and drag them over to **Lights controller**

4. Create rule:
   * Select the **Lights Controller** asset and note down its asset ID (the last part of the URL, see above figure)
   * Go to the `Rules` page, click the `+` icon, and select `Groovy`. A basic Groovy Rule example will appear in the code editor, remove this example
   * Copy the [Group Control Rule](https://github.com/openremote/openremote/blob/master/test/src/test/resources/org/openremote/test/rules/ChildAssetControl.groovy) into the code editor
   * In the code editor, replace the asset ID of the `parentAssetId` variable with the asset ID of your **Lights Controller** asset
   * Name the rule **Lights Controller rule** and click `SAVE`

After following the above steps, you should be able to control **Light 1** and **Light 2** simultaneously by clicking on the `On off` button of the **Lights Controller**. You can still control lights individually, but their value is overwritten each time the **Lights Controller** is used. You can use this rule as a starting point for your own custom group rules.

# See Also
- [[Create Rules|User-Guide:-Create Rules]]
- [[Manager UI|User-Guide:-Manager-UI]]