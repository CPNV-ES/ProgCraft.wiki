# Why they exist
The goal of the UIElements is to unify the drawing of shapes and widgets while allowing for interface design that adapts to the window size.

The base principle is that All UIElements are built using other UIElements.

# How to use them
## Create a basic UIElement
For this section, we will create a simple element containing a button that increments a counter when clicked
1. Create the element class

    ```ruby
        class Counter < UIElement
        end
    ```
    ___


2. Build a text and a button

    ```ruby
        class Counter < UIElement
            def build
                @sub_elements[:incr_text] = Text.new(@root, "0")
                @sub_elements[:incr_button] = Button.new(@root, "Click me!")
            end
        end
    ```
    As you see, to add a sub element you simply instanciate another UIElement inside of the @sub_elements Hash.

    All UIElements take @root as the first parameter (reference to the game window)

    For `Text` and `Button`, the second parameter is the text (lookup the element constructor for specific parameters).
    ___


3. Add constraints (positionning)

    Now we have to tell the elements where they are positionned and how big they should be.  
    ```ruby
        class Counter < UIElement
            def build
                @sub_elements[:incr_text] = Text.new(@root, "0"){
                    @rectangle.assign(width: 200, height: 100)
                }
                @sub_elements[:incr_button] = Button.new(@root, "Click me!"){
                    @rectangle.relative_to(x: 210).assign!(width: 200, height: 100)
                }
            end
        end
    ```
    @rectangle represents the parent dimensions, in this example the `Counter` dimensions.  
    - For the text, we want to keep the parent position so we are only assigning the width and height that we want.
    - For the button, we want to position it after the text so we add `210` to the parent `x` position with `relative_to`.

    The constraints are passed in a block to the constructor because they will be invoqued on every parent rectangle change. This itself is a shorthand for the `elem.constrain` method.
    ___


4. Click event

    To add a click event on a button, we have the `onclick` shorthand. But for this example we are going to use the full way.

    ```ruby
        class Counter < UIElement
            def build
                @sub_elements[:incr_text] = Text.new(@root, "0"){
                    @rectangle.assign(width: 200, height: 100)
                }
                @sub_elements[:incr_button] = Button.new(@root, "Click me!"){
                    @rectangle.relative_to(x: 210).assign!(width: 200, height: 100)
                }
                
                val = 0
                @sub_elements[:incr_button].add_event('mouse_down', {button: Gosu::MsLeft}) do
                    val += 1
                    @sub_elements[:incr_text].string = val
                end
            end
        end
    ```


# How do they work (technical)
they don't