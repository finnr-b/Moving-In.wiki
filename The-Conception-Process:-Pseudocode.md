I wrote pseudocode scripts before I began production to understand how they would work in my game. To start, here is my player script with dialogue features included:

### Player Psuedocode: ###
`

    CLASS Player
    VARIABLES:
        moveSpeed (Float)
        rb2d (Rigidbody2D)
        moveInput (Vector2)

        dialogueUI (DialogueUI, Serialized)
        GET DialogueUI => dialogueUI

        Interactable (IInteractable, Property)

    FUNCTION Start()
        // Initialization logic (currently empty)

    FUNCTION Update()
        // Movement
        SET moveInput.x TO Horizontal axis input * DeltaTime
        SET moveInput.y TO Vertical axis input * DeltaTime

        NORMALIZE moveInput

        SET rb2d.velocity TO moveInput * moveSpeed

        // Dialogue handling
        IF dialogueUI.IsOpen THEN RETURN

        SET input TO (Horizontal axis input, Vertical axis input)
        MOVE rb2d position BY input normalized * (moveSpeed * FixedDeltaTime * 4)

        IF 'E' key is pressed THEN
            IF Interactable is NOT null THEN
                CALL Interactable.Interact(this)
`
Next, I wrote some pseudocode for the camera to follow the player when they move. Here's how it looks:

### Camera Follow Pseudocode: ### 
`

    CLASS Following
    VARIABLES:
        objectToFollow (GameObject)
        speed (Float) = 2.0

    FUNCTION Update()
        SET interpolation TO speed * DeltaTime

        SET position TO current transform position
        SET position.y TO Lerp(current y position, objectToFollow's y position, interpolation)
        SET position.x TO Lerp(current x position, objectToFollow's x position, interpolation)

        SET transform position TO position

`

Third and finally, I wrote some pseudocode for the pause menu. With the pause menu, I aim to include buttons for the player to resume, go back to the main menu and quit to desktop. Here's how it looks:

### Pause Menu Psuedocode: ### 
`

    CLASS PauseMenu
    VARIABLES:
        pauseMenu (GameObject)
        isPaused (Boolean, Static)

    FUNCTION Start()
        SET pauseMenu to inactive

    FUNCTION Update()
        IF Escape key is pressed THEN
            IF isPaused THEN
                CALL ResumeGame()
            ELSE
                CALL PauseGame()

    FUNCTION PauseGame()
        SET pauseMenu to active
        SET Time.timeScale to 0 (Pause the game)
        SET isPaused to true

    FUNCTION ResumeGame()
        SET pauseMenu to inactive
        SET Time.timeScale to 1 (Resume the game)
        SET isPaused to false

    FUNCTION GoToMainMenu()
        SET Time.timeScale to 1 (Ensure time is normal)
        LOAD scene "MenuScreen"

    FUNCTION QuitGame()
        EXIT application
        PRINT "Application Has Quit."
`