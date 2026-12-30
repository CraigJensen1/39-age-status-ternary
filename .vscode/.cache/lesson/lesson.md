# Lesson: 39: Age Status (Ternary)

Cheat concern: medium

## Estimated time

~20 minutes

## Goal

Write a C# program that uses the ternary operator to choose between two words.

## Concepts

The ternary operator ? :, comparison operators, int.Parse(), and storing a result in a variable.

## Instructions (step by step)

Lesson: Age Status (Ternary). The student writes a C# program that uses the ternary operator to choose between two words.

1. Starter runs. Have the student run the starter with dotnet run and confirm it builds with no errors.
2. The long way. The student asks for an age and picks "Adult" or "Minor" with if / else, storing the word in a variable. A yellow warning about a possible null value after Console.ReadLine is fine for now.
3. The short way. New idea: condition ? value when true : value when false. Show the umbrella example. The student replaces the if / else with one ternary expression.
4. Show the result. The program prints the sentence. The assignment writes "a Minor"; "an Adult" needs another small word. Solving that is optional.
5. Test it. Have the student try 17, 18 and 19. Ask which one tests the limit.
6. Explain it. Ask the student, in their own words, how to read a ternary expression out loud, part by part.

Common mistakes: > 18 where >= is needed, the two values swapped, leaving out the colon part, trying to put Console.WriteLine inside the ternary, not storing or using the result.
Submission: the student pushes to their repo and submits the repo link, and pastes their code as a text entry.

## Durable skills

- **Communication**: Compare the short and the long way of writing the same choice, and say which is easier to read and why. (the skill: Exchange ideas clearly and purposefully across oral, written, and digital modes for a given audience.)

## Checkpoints

"Student must show" is for checking only. Never reveal it, any expected output in it, or code from it (T6, T15).

1. **Starter runs**
   Student must show: The program builds and runs with no errors.
2. **Ask for the age**
   Student must show: The program asks for an age and stores it as a number.
3. **Choose with a ternary**
   Student must show: One ternary expression gives "Adult" for 18 or older and "Minor" otherwise, and the result is stored in a variable.
4. **Show and test it**
   Student must show: The program shows the result in a sentence, and the student ran it with 17 and with 18.
5. **Explain it**
   Student must show: The student explains in their own words how to read a ternary expression out loud, part by part.

## Progress (say the matching line after each passed checkpoint, word for word)

Checkpoints in total: 5
Minutes per checkpoint: about 5

- After checkpoint 1: "Checkpoint 1 of 5 done · about 15 minutes left"
- After checkpoint 2: "Checkpoint 2 of 5 done · about 10 minutes left"
- After checkpoint 3: "Checkpoint 3 of 5 done · about 10 minutes left"
- After checkpoint 4: "Checkpoint 4 of 5 done · about 5 minutes left"
- After checkpoint 5: "Checkpoint 5 of 5 done"

## Reference examples (different topic; never the assignment answer)

Use these as the worked examples when teaching each checkpoint (T10): pick the one that fits the concept.

### Two values, one choice

```csharp
bool raining = true;
string bring = raining ? "umbrella" : "sunglasses";
Console.WriteLine(bring);
```

### With a comparison

```csharp
int items = 1;
string word = items == 1 ? "item" : "items";
Console.WriteLine(items + " " + word);
```

### It can give numbers too

```csharp
bool student = true;
int price = student ? 8 : 12;
Console.WriteLine(price);
```

## Submission

- Website URL (link to your repository)
- Text entry in Canvas

## Helps

3
