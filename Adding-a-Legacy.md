Since legacies are perhaps the main feature of this mod, adding a legacy means you're gonna have to jump between quite a few files. For a legacy to be fully implemented, it requires:
* A legacy implementation class (under the package _lorien.legacies.legacies.implimentations_)
* A legacy blesser (same as adding any other item, for the class see the package _lorien.legacies.items.blessers_)
* An entry in LegacyDataHolder (under the package _lorien.legacies.legacies.worldSave_)
* The ability to be loaded in the LegacyLoader class (under the package _lorien.legacies.legacies_)
* An entry in the LegacyManager class (under the package _lorien.legacies.legacies_)

If the legacy wants to be toggleable, there are also some extra steps.
* LegacyManager must be changed slightly
* A new key binding must be added in KeyBindings (it's pretty straightforward, see the package _lorien.legacies.legacies_)

For this example, let's pretend we're creating the Accelix legacy, that grants the player speed.

## Legacy Implementation Class
Legacy implementations are polymorphic, extending the class _Legacy_. They have a few required methods and follow a general structure in order to be easy to understand and maintain. Though not 100% demanded, it is advised you follow this pattern. For our example legacy, let's create a class called _AccelixLegacy_ under the implementations class. Our class might look like this:



	package lorien.legacies.legacies.implementations;

	// (Import statements)

	public class AccelixLegacy extends Legacy
	{

		public AccelixLegacy()
		{
			// We must define these properties
			LEGACY_NAME = "Accelix"; 
			DESCRIPTION = "grants super speed at will";
		}
		
		//Called every tick by LegacyManager, both client and server side. 
		//_player_ is the player that has the legacy.
		@Override
		public void computeLegacyTick(EntityPlayer player)
		{
			if (toggled) // I want this legacy to be toggleable, so I've added this if statement. If it didn't need to be toggleable, I wouldn't need this
				player.addPotionEffect(new PotionEffect(Potion.getPotionFromResourceLocation("speed"), 1, 35, true, false)); // This line adds the speed effect to the player
		}
		
	}

## Legacy Blesser Class
Adding a legacy blesser isn't that difficult, you just need to make sure you remember all the steps, such as adding the item in ModItems, and adding entries in src/main/resources/* . If you're unsure on if you've done everything correctly, run the mod and try using the blesser item. Compare it to other blessers - does it perform the same way?

## LegacyDataHolder
Rather trivial, just follow the conventions set by the other legacies.

## LegacyLoader
Getting this right is crucial, as otherwise, players won't be able to get your legacy. You'll need to:
* Increment the constant NUMBER_OF_LEGACIES (at the top of the file) by 1
* Add your legacy in loadLegacyImplimentations() (yes I know that's a spelling mistake)
* Add your legacy in saveLegacyImplimentations (yet again I misspelt - or misspelled in American English 😉 - _implimentations_)
* Add your legacy in generateLegacyImplimentations (yeah, I should really get around to fixing that someday...) under both occurrences
* Added your legacy in checkIfLegacyAlreadyAssigned

## LegacyManager
At the top of the file, add a new instance of the legacy, and a boolean for if it's enabled. Here's some examples:

	public LumenLegacy lumenLegacy;
	public boolean lumenLegacyEnabled;
	
	public NoxenLegacy noxenLegacy;
	public boolean noxenLegacyEnabled;
	
	public SubmariLegacy submariLegacy;
	public boolean submariLegacyEnabled;

In the constructor, you'll also need to call the legacy implementation's constructor, like this:

	lumenLegacy = new LumenLegacy();
	noxenLegacy = new NoxenLegacy();
	submariLegacy = new SubmariLegacy();

Next, in onPlayerTick() add your legacy to the list, like this:

	if (lumenLegacyEnabled)
		lumenLegacy.computeLegacyTick(event.player);
			
	if (noxenLegacyEnabled)
		noxenLegacy.computeLegacyTick(event.player);
			
	if (submariLegacyEnabled)
		submariLegacy.computeLegacyTick(event.player);

If you want your legacy to be toggleable, add an entry under onKeyPress(). Look at the code if you're not sure how to do that (ignore Lumen).

## Using key bindings with the class KeyBindings
Just look at the class, and copy what's already there. Make sure to add the key binding to en_us.lang and other language files (if they exist) under src/main/resources/assets/lorienlegacies/lang