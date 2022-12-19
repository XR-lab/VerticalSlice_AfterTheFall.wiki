# *Walk Sound Effect*
> *Functional Design*

The walk sound effect is needed for the player so that he/she knows that the character is moving and it will immerse the player more into the world.

> *Technical Design*

### Play Walk Audio

The `Play Walk Audio` function needs to be triggered every frame that the player is moving and has 2 parameters, called `Velocity : Vector` and `StepsPerMinute : Integer`.

`Velocity` needs to be connected with the movement direction or input done by the player as it is used to detect a change in the speed of the character.
`StepsPerMinute` will set the number of steps heard within a minute.

![afbeelding](https://user-images.githubusercontent.com/78432932/208396741-a9605ae6-d3cc-42f1-b185-bc76b88482c6.png)
![afbeelding](https://user-images.githubusercontent.com/78432932/208397895-2ccb6320-699b-45fa-ad26-aeb2b78a8fca.png)

IF however, you want to use a single step, because of the teleport mechanic, you can use the Trigger Name `SingleStepTrigger` this will grab a random step sound effect to play. 

![afbeelding](https://user-images.githubusercontent.com/78432932/208401869-580aec83-877e-438a-8394-6e81c070aed7.png)
![afbeelding](https://user-images.githubusercontent.com/78432932/208401780-79fa8da7-0409-431b-9241-0612f7352325.png)

