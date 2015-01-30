The program searches the folder you give it for .java files.

It then uses those files to determine which classes extends from Presenter, PresenterWidget or TabContainerPresenter.

Once it knows the name of every Presenter it then searches the directory again looking for slots.

It will find and upgrade 100% of contentslots.

Object slots are more difficult.  In this case it looks for any statement in your code that calls a method with one of the following names (setInSlot, removeFromSlot, clearSlot, addToSlot).

If it can determine that that method is called on a Presenter then it knows that the first argument passed to it is a slot.

In a small number of cases if it can't determine whether the method is part of a Presenters API it then prompts the user to confirm that the first parameter is a slot.  (This should barely every happen, but there is some room for improvement in detecting if the call is made on a Presenter. It can never be 100% perfect because the tool has no knowledge of dependencies.)

Once it's found all the slots it rewrites them to use `Slot<Presenter<?>>` instead of Objects.