Unfortunately, installing Papyrus-GEFx in Eclipse is not straightforward.

Papyrus-GEFx requires JavaFX (Including the javafx-swt.jar library) , which has never played well with Eclipse/OSGi. E(fx)clipse does a great job at making JavaFX classes available to Eclipse/OSGi bundles, but the strategy has changed with every new version of Java.

For Linux, SWT recently dropped the support for GTK2 (Starting with Eclipse 2018-12) to focus on GTK3, which was the only version of GTK supported by JavaFX until JavaFX 9.

Because Papyrus-GEFx tries to follow the latest version of Eclipse and Papyrus, we recently had to move to Java 11 (https://github.com/eclipsesource/papyrus-gefx/issues/34)

Papyrus-GEFx is still a product in development, so it has never been deployed; which is another reason why it's still difficult to install it.

## How to install

In order to use Papyrus-GEFx, you will need to add the following update sites:

- http://download.eclipse.org/releases/2019-03 for Eclipse & Papyrus (Should be present by default)
- https://download.eclipse.org/efxclipse/runtime-released/3.5.0/site for E(fx)clipse
- https://downloads.efxclipse.bestsolution.at/p2-repos/openjfx-11/repository/ for JavaFX 11
- https://ci.eclipse.org/papyrus/job/Papyrus-GEFx-Integration/lastSuccessfulBuild/artifact/repository/ for Papyrus-GEFx

You need to install the following features:

- Eclipse 2018-03 (IDE or Platform)
- JavaFX (You may need to uncheck "Group items by category" in order to see the features):
  - openjfx.standard.feature
  - openfx.swing.feature
  - openfx.swt.feature
- Papyrus for UML
- Papyrus GEF4 Connector Feature

You then need to make sure Eclipse is running with Java 11, and add the following eclipse.ini arguments, after -vmargs:

```
-vmargs
-Dosgi.framework.extensions=org.eclipse.fx.osgi
-Dorg.osgi.framework.bundle.parent=ext
```