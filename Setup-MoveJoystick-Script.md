The Inspector on the Script should looke similar to this.

![](https://imgur.com/Ybw7FvG.png)

In the radio telescope scene, navigate to 
OptionsMenu/ControlStation/Top/JointContainer/Joystick/Interactable.Primary_Grab.Secondary_swap/InteractionLogic/Interactable.GrabLogic/Interactable.GrabEvent.Stack/InputRecievers/

![](https://imgur.com/SVUSQna.png)

Select InputGameobjectGrab
In the Inspector, in the Game Object Event Proxy Emitter, Add another game object to the Emitted script so that it looks like this

![](https://imgur.com/11a0Iuh.png)

Repeat the same thing but with InputGameObjectUngrab

![](https://imgur.com/S3GM1Zi.png)

Then Setup like this in the inspector

![](https://imgur.com/e1lu5Jr.png)

Make sure the checkbox is unchecked in the Grab object, and checked in the Ungrab object