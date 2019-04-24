Since legacies are perhaps the main feature of this mod, adding a legacy means you're gonna have to jump between quite a few files. For a legacy to be fully implemented, it requires:
* A legacy implementation class (under the package _lorien.legacies.legacies.implimentations_)
* A legacy blesser (same as adding any other item, for the class see the package _lorien.legacies.items.blessers_)
* An entry in LegacyDataHolder (under the package _lorien.legacies.legacies.worldSave_)
* The ability to be loaded in the LegacyLoader class (under the package _lorien.legacies.legacies_)
* An entry in the LegacyManager class (under the package _lorien.legacies.legacies_)

For this example, let's pretend we're creating the Accelix legacy, that grants the player speed.

## Legacy Implementation Class
Legacy implementations are polymorphic, extending the class _Legacy_. They have a few required methods and follow a general structure in order to be easy to understand and maintain. Though not 100% demanded, it is advised you follow this pattern. For our example legacy, let's create a class called _AccelixLegacy_ under the implementations class. Our class might look like this:

``

``