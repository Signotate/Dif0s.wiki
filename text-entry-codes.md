# Hand Codes

A hand configuration can be represented by the following text codes.
Each hand code consists of 4 parts


1.  Dominant / non-dominant indicator
    * **D**     dominant hand
    * **ND**     non-dominant hand
2. Starting or ending configuration indicator
    * **s**     starting shape
    * **e**    ending shape

    Ex. **Ds** dominant hand starting shape (beginning of sign)
2. Two-letter orientation code
    The first letter describes the palm, and the second describes the fingers. Note: finger orientations always describe the direction the fingertips point when fingers are fully extended.
    * **u**     up
    * **d**     down
    * **f**     forward (away from signer)
    * **b**     body (toward signer)
    * **i**     in (toward opposite side)
    * **o**     out (toward same side)

    Ex. **uf** describes a hand with the palm facing up and the fingers facing forward. **Ds uf** describes a starting orientation for the dominant hand with the palm up and the fingers forward.
3. Finger configurations

    Fingers are indicated by the following digits
    * **0**     thumb
    * **1**     index
    * **2**    middle
    * **3**     ring
    * **4**     pinky

    Each finger or group of fingers can be configured by the following
    * **-**     folded onto palm (default)
    * **+**    extended and straight
    * **x**     parallel to palm (0 only)
    * **s**     spread (does not touch adjacent fingers)
    * **b**     bent (bent at secondary joints, away from palm)
    * **r**     round (bent at primary and secondary joints)
    * **t**     taper (bent at primary joint, attached to palm)
    * **c**     contact (tip of finger contacts tip of thumb)
    * **X**     cross (fingers overlap)

    Ex. **0- 1234+s** describes a ‘four’ shape, in which the thumb (**0**) is folded against the palm (**-**) and all other fingers (**1234**) are extended (**+**) and spread apart (**s**).

Note: There are four hand configurations for each sign, **Ds**, **NDs**, **De**, and **NDe**.  In Dif0s, each of these has a separate text box, and so the prefix code should not be entered.

#### Full Hand Code Example
![Dsfu_01tc_234+.svg](/uploads/00bba6250d9f27936f8f7d577112041c/Dsfu_01tc_234+.svg.png)

#### More examples
| Dsfu 01tc 234+ | Debd 1234r | Dsiu 1b | NDeif 0s |
| :---: | :---: | :---: |  :---: |
| ![hand_Dsfu_01tc_234+.svg](/uploads/2c43fd05d4d4071202e6c37a6caacd7d/hand_Dsfu_01tc_234+.svg.png) | ![hand_Debd_1234r.svg](/uploads/2a6a4d59a85868d8994a85bc9c40bd9e/hand_Debd_1234r.svg.png) | ![hand_Dsiu_1b.svg](/uploads/60da1877856390c93af5ff6957e4a1d2/hand_Dsiu_1b.svg.png) | ![hand_NDeif_0s.svg](/uploads/bb80f09c958706701dcd6a2d37812526/hand_NDeif_0s.svg.png) |

The <a href="https://bleegiimuus.wordpress.com/home/silorth-sign-language-orthography/">SiLOtrh</a> (&copy; 2017 <a href="https://bleegiimuus.wordpress.com/">Brenda Clark</a>) hand diagrams above are licensed under <a href="http://creativecommons.org/licenses/by-nc-sa/4.0/">CC BY NC SA 4.0</a>

### Preprogrammed finger configurations

(based on ASL alphabet)

* **A** 0x
* **B** 1234+
* **C** 01234r
* **D** 1+ 0234rc
* **E** 01234b
* **F** 01tc 234+s
* **G** 01t
* **H** 012t
* **I** 4+
* **K** 0+c 12+s
* **L** 01+
* **O** 01234rc
* **S** 01234-
* **U** 12+
* **V** 12+s
* **W** 123+s
* **X** 1b
* **Y** 04+

# Movement Codes
Movement of the hands and other body parts are indicated by the following codes.

1. The location of movement is defined by one of the following indicators. (These are also Dif0s prefix codes that accompany text boxes and should not be entered by the user).
    * MD     movement of dominant hand
    * MND     movement of non-dominant hand
    * ML     movement of the location
2. Directions
These codes create an arrow, and can be combined to create diagonals or alternating movement.
    * **r**     right
    * **l**     left
    * **u**     up
    * **d**     down
    * **i**     in (toward opp side)
    * **o**     out (toward same side)
    * **f**     forward (away from signer)
    * **b**     body (toward signer)
    * **sl**     slash (/)
    * **bs**     backslash (\)
    * **short**    shorter movement
3. Other movement codes
    * **rep**     repeat
    * **c**     contact
    * **t**     tap
    * **alt**     alternate
    * **spiral**
    * **circle**
    * **arc**
    * **shake**
    * **w**     wiggle
    * **wf**     wiggle fingers
    * **rotate**

# Location Codes
Codes for locations are as follows.

The location text box in Dif0s is indicated by **L**.

1. General Locations

    These descriptors give a broad location, such as the whole head or face. More specific locations can be defined in the following ‘specifications’ section.
    * **h**     head
    * **neck**
    * **f**     face
    * **fh**     forehead
    * **temp**     temple
    * **ear**
    * **brow**
    * **eye**
    * **chk**     cheek
    * **n**     nose
    * **m**     mouth
    * **lip**
    * **chin**
    * **j**     jaw
    * **zero**     zero space (in front of torso)
    * **sh**     shoulder
    * **high**
    * **low**
    * **d**     dominant side
    * **nd**     nondominant side
    * **cross**     opposite side

2. Specifications

    These codes combine with the locations in part 1. Head and torso locations are described on a grid (see X).

    1. Proximity

        These codes proceed a location to indicate how close a sign comes to making contact. They are required in order to define a specific location.
        * **C**     contact
        * **N**     near
        * **F**    far

    2. Horizontal

        Horizontal grid points are described from the center out. For non-center positions, the side is defined by a proceeding dominant or non-dominant marker.
        * **D**    dominant side
        * **ND**    non-dominant side
        * **center** (over head, top head, neck, brow, lip, mouth, shoulder, zero)
        * **near** (zero, hip)
        * **far** (under head, zero, hip)
        * **tip** (nose)
        * **corner** (eye)
        * **cap** (shoulder)

    3. Vertical
        * **over** (head)
        * **top** (head)
        * **high** (head, zero)    
        * **mid** (head, nose, zero)
        * **low** (head, zero)
        * **under** (head, eye)
        * **lobe** (ear)

# Non-manual Codes

* **NM** non-manuals
* **F** face (can add whole faces here, e.g. 'Fgrowl'; defaults for each feature pop up as you enter capital letter codes)
<br>
<br>
* **fhw** forehead wrinkle
* **nw** nose wrinkle (changes mouth position)
<br>
<br>
* **B** brow(s)
* **d** dominant (sides optional, default apply to both)
* **nd** non-dominant
* **neut** neutral (default)
* **f** furrow
* **f+** furrow+ (+ = add wrinkle line)
* **r** raised
* **rc** raise/center (worry)
* **rc+** raise/center+ (worry+)
<br>
<br>
* **E** eye(s) (sides optional, default apply to both)
* **d** dominant
* **nd** non-dominant
* **neut** neutral (default)
* **sq** squint
* **cl** closed
* **wide**
<br>
<br>
* **G** gaze
* **f** forward (default)
* **r** right
* **l** left
* **d** down (also changes the shape of the eye)
* **u** up
* **cross** (can combine directions)
 <br>
<br>
* **CHK** cheek (sides optional, default apply to both)
* **d** dominant
* **nd** non-dominant
* **out** puff out
* **in** suck in
<br>
<br>
* **M** mouth (position changes if 'nw' added)
* **neut** neutral (default)
* **rnd** rounded
* **sm** smile
* **fr** frown
* **gr** grimace/growl
* **grin**
* **smirk** (half grin)
* **open** (combines with 'to')
* **open+** (open wide)
* **to** tongue out (combines with 'open')
* **purse**
* **purse+** (purse wide)
* **wince**


#### Other NMs

(combine with movement codes and D/ND, default is both sides for shoulder, D for everything else)

* **SH** shoulder (up, down, rep, alt)
* **H** head (up, down, left, right, rep)
* **shake** (= left-right rep)
* **nod** (= up-down rep)
* **tilt** (left or right)
* **T** torso (left, right, up, down, forward, body, rep, alt)
* **HIP** (bottom of torso; left, right)
* **ELB** elbow (up, down, rep, alt)
* **KN** knee (up, down, rep, alt)
* **F** foot (up, left, right)

<br>
<br>

Copyright &copy; 2017, Brenda Clark and Greg Clark

<a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-nc-sa/4.0/88x31.png" /></a><br />Unless otherwise stated, this work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-nc-sa/4.0/">Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License</a>.
