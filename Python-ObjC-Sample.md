```python
#!/usr/local/bin/python3

from Foundation import *
from AppKit import *
from PyObjCTools import AppHelper


class Controller:
    def newMenuItem(title, action, key):
        appMenu = NSMenu.alloc().init()
        appMenuItem = NSMenuItem.alloc().init()
        quitMenuItem = NSMenuItem.alloc().initWithTitle_action_keyEquivalent_(title, action, key)
        appMenu.addItem_(quitMenuItem)
        appMenuItem.setSubmenu_(appMenu)
        return appMenuItem

    def newButton(title, action, target):
        button = NSButton.alloc().initWithFrame_(NSMakeRect(100, 100, 100, 30))
        button.setTitle_(title)
        button.setTarget_(target)
        button.setAction_(action)
        return button


class AppDelegate(NSObject):
    def applicationDidFinishLaunching_(self, notification):
        # Window
        self.window = NSWindow.alloc().initWithContentRect_styleMask_backing_defer_(NSMakeRect(100, 100, 300, 200), 0x0F, 2, False)
        self.window.setTitle_("UAF Asset")

        # Main Menu
        mainMenu = NSMenu.alloc().init()
        NSApp().setMainMenu_(mainMenu)

        # Menu Item
        menuItem = Controller.newMenuItem("Quit", "terminate:", "q")
        mainMenu.addItem_(menuItem)

        # Button
        button = Controller.newButton("Click Me", "buttonClicked:", self)
        self.window.contentView().addSubview_(button)

        # Show
        self.window.makeKeyAndOrderFront_(None)

    def applicationShouldTerminate_(self, sender):
        return True

    def buttonClicked_(self, sender):
        print("Button clicked!")


if __name__ == "__main__":
    app = NSApplication.sharedApplication()
    delegate = AppDelegate.alloc().init()
    app.setDelegate_(delegate)
    AppHelper.runEventLoop()
```