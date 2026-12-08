# Ex.No: 10 – Implementation of 2D/3D Game

**DATE:** 08-12-2026

**REGISTER NUMBER:** 212225240046

**NAME:** Harikrishna M

### AIM:
To develop a 3D Football Game using Unity with player movement, football kicking, goal detection, and score management.

### Algorithm:
1. Start the Unity application.
2. Create a new 3D game project.
3. Create the football ground using a Plane.
4. Create the player using a Capsule.
5. Create a Football using a Sphere.
6. Add Rigidbody and Collider components to the Football.
7. Write a C# script to control player movement.
8. Implement football kicking functionality using the Space key.
9. Create goalposts and a GoalZone using appropriate GameObjects.
10. Implement a GoalDetector script to detect when the football enters the goal.
11. Create a Canvas and ScoreText using TextMeshPro.
12. Create a UIManager script to update the scoreboard.
13. Connect the UIManager and Football objects to the GoalDetector.
14. Run the game and test the player movement, kicking, and goal-scoring functionality.

### Program:
**Program 1: PlayerController.cs**

```csharp
using UnityEngine;

public class PlayerController : MonoBehaviour
{
    public float moveSpeed = 5f;

    void Update()
    {
        float h = Input.GetAxis("Horizontal");
        float v = Input.GetAxis("Vertical");

        Vector3 movement = new Vector3(h, 0, v);

        transform.Translate(
            movement * moveSpeed * Time.deltaTime
        );
    }
}
```

**Program 2: UIManager.cs**

```csharp
using UnityEngine;
using TMPro;

public class UIManager : MonoBehaviour
{
    public TMP_Text scoreText;
    private int score = 0;

    void Start()
    {
        UpdateScore();
    }

    public void AddGoal()
    {
        score++;
        UpdateScore();
    }

    void UpdateScore()
    {
        scoreText.text = "Score: " + score;
    }
}
```

**Program 3: GoalDetector.cs**

```csharp
using UnityEngine;

public class GoalDetector : MonoBehaviour
{
    public UIManager uiManager;
    public Rigidbody football;

    private Vector3 startPosition;

    void Start()
    {
        startPosition = football.position;
    }

    void OnTriggerEnter(Collider other)
    {
        if (other.CompareTag("Football"))
        {
            uiManager.AddGoal();

            football.linearVelocity = Vector3.zero;
            football.angularVelocity = Vector3.zero;

            football.position = startPosition;
        }
    }
}
```
### Output :
<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/08225c5e-9d51-41f4-bf61-8a27727a4f44" />

<img width="1918" height="1078" alt="image" src="https://github.com/user-attachments/assets/bba3a8c9-8cf1-40b7-bd65-cc98bb1c227f" />

### Result:
Thus, the 3D Football Game was successfully developed using Unity with player movement, football kicking, goal detection, and scoreboard management using C# scripting and game AI concepts.
