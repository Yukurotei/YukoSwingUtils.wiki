# JComponents
JComponents is the parent class of all components in Swing. Things like buttons, panels, labels, are all extended from JComponents.

# AnimatedJComponent
A special type of JComponent (in this library). The render function had to be re-written to support opacity and rotation transforms, hence why this is mainly used for animateFade and animateScale.