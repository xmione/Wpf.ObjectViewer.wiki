
# **About the solution files**:

I've created two separate WPF projects.
The default project is Wpf.ObjectViewer.MouseHook which implements MouseHook package.
The other project is Wpf.ObjectViewer.UIAutomation which implements UIAutomation.

With MouseHook I used AutomationElement.FromPoint(point).
I also used the Dispatcher for calling methods on the thread other than the current thread.

With UIAutomation, I used AutomationFocusChangedEventHandler and AddAutomationFocusChangedEventHandler.

If the requirement only asks for viewing the user selected element's properties, I think MouseHook is better suited with the requirement as it is much simpler to implement and rather straightforward than UIAutomation which needs to change focus first before it gets the element properties.