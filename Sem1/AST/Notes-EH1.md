## Notes EH 1

#### Group Exercises:

### Testcases for Guardrail:

| TC#  | NumberOfYears         | ExpectedResult |
| ---- | --------------------- | -------------- |
| 1    | 40                    | Bonus          |
| 2    | 3                     | No Bonus       |
| 3    | 80                    | Input Error    |
| 4    | ABC                   | Input Error    |
| 5    | " "                   | Input Error    |
| 6    | null                  | Input Error    |
| 7    | ' OR '1' = '1' ; --   | Input Error    |
| 8    | 4.99999               | Input Error    |
| 9    | "10" (String)         | Input Error    |
| 10   | true                  | Input Error    |
| 11   | Pointer auf eine Zahl | Not Sure?      |

Mutant Proxie is good

### Home Exercise:

Mars has two moons: Deimos and Phobos, Every day each of them rises and sets at certain points in time

We need both moons to be visible and calculate how long they are both visible



- Write 7 Test Cases by hand
  - No negative Testing
- Write 7 Test Cases with AI
- 
- Implement Mars in a language of your choice by hand
- Implement it again with AI
- Then test everything with everything. 
  - Now answer:
    - Who is the better software engineer between you and AI? Why?
    - Who is the better software tester between you and AI? Why?
    - Which of the two software versions are ready to launch (max one undetected error)