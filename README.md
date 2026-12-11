
# CGPA Calculator Using Flex and Bison

## Team Members

| S. No. | Name |
|:---:|---|
| 1 | Sandya S |
| 2 | Bharathy M |
| 3 | Laxmi Priya N |
| 4 | Pavithra S |

---

## AIM

To develop a menu-driven CGPA Calculator using Flex and Bison that accepts grades and credits for multiple subjects across different semesters, calculates the GPA for each semester, and computes the final CGPA.

## ALGORITHM

1. Start the program.
2. Display the menu with three options:
   - 1 – Add Subject
   - 2 – Next Semester
   - 3 – Finish Program
3. If the user selects option 1:
   - Read the subject grade and credit.
   - Convert the grade into its corresponding numerical grade point using the `grade_to_point()` function.
   - Calculate weighted grade points by multiplying the grade point by the credit.
   - Store the weighted grade points and credits.
4. If the user selects option 2:
   - Calculate the current semester GPA using the formula:

   \[
   GPA = \frac{\sum(GradePoint \times Credit)}{\sum Credit}
   \]

   - Add the semester totals to the overall totals.
   - Reset the current semester values and proceed to the next semester.
5. If the user selects option 3:
   - Calculate the GPA of the current semester if subjects have been entered.
   - Calculate and display the final CGPA.
6. Terminate the program.

## GRADE POINT MAPPING

| Grade | Grade Point |
|:---:|:---:|
| O | 10 |
| A+ | 9 |
| A | 8 |
| B+ | 7 |
| B | 6 |
| C | 5 |
| P | 4 |
| F- | 0 |

## PROGRAM

The implementation consists of two source files.

### 1. FLEX PROGRAM (`cgpa.l`)

```c
%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>
#include "cgpa.tab.h"
%}

%option noyywrap

%x GRADE_MODE CREDIT_MODE

%%

<INITIAL>[ \t\r\n]+       ;

<INITIAL>"1"              { BEGIN(GRADE_MODE); return MENU1; }
<INITIAL>"2"              { return MENU2; }
<INITIAL>"3"              { return MENU3; }

<GRADE_MODE>(A\+|B\+|O|A|B|C|P|F-) {
                            yylval.grade = strdup(yytext);
                            BEGIN(CREDIT_MODE);
                            return GRADE;
                          }

<CREDIT_MODE>[0-9]+       {
                            yylval.credit = atoi(yytext);
                            BEGIN(INITIAL);
                            return CREDIT;
                          }

<GRADE_MODE>[ \t\r\n]+    ;
<CREDIT_MODE>[ \t\r\n]+   ;

.                         { printf("Invalid input: %s\n", yytext); }

%%
```

### 2. BISON PROGRAM (`cgpa.y`)

```c
%{
#include <stdio.h>
#include <stdlib.h>
#include <string.h>

int yylex(void);
void yyerror(const char *s);

double semester_points = 0;
int semester_credits = 0;

double total_points = 0;
int total_credits = 0;

int semester = 1;

int grade_to_point(char *grade)
{
    if(strcmp(grade, "O") == 0) return 10;
    if(strcmp(grade, "A+") == 0) return 9;
    if(strcmp(grade, "A") == 0) return 8;
    if(strcmp(grade, "B+") == 0) return 7;
    if(strcmp(grade, "B") == 0) return 6;
    if(strcmp(grade, "C") == 0) return 5;
    if(strcmp(grade, "P") == 0) return 4;
    if(strcmp(grade, "F-") == 0) return 0;

    return -1;
}
%}

%union {
    char *grade;
    int credit;
}

%token MENU1 MENU2 MENU3
%token <grade> GRADE
%token <credit> CREDIT

%%

program:
    commands
    ;

commands:
    %empty
    | commands command
    ;

command:

    MENU1 GRADE CREDIT
    {
        int point = grade_to_point($2);

        if(point >= 0 && $3 > 0)
        {
            semester_points += point * $3;
            semester_credits += $3;

            printf("Subject added successfully!\n");
        }
        else
        {
            printf("Invalid grade or credit!\n");
        }

        free($2);

        printf("\n1. Add subject\n");
        printf("2. Next semester\n");
        printf("3. Finish\n");
    }

    | MENU2
    {
        if(semester_credits > 0)
        {
            double gpa = semester_points / semester_credits;

            printf("\nSemester %d GPA = %.2f\n",
                   semester, gpa);

            total_points += semester_points;
            total_credits += semester_credits;

            semester_points = 0;
            semester_credits = 0;

            semester++;
        }
        else
        {
            printf("No subjects entered!\n");
        }

        printf("\n1. Add subject\n");
        printf("2. Next semester\n");
        printf("3. Finish\n");
    }

    | MENU3
    {
        if(semester_credits > 0)
        {
            double gpa = semester_points / semester_credits;

            printf("\nSemester %d GPA = %.2f\n",
                   semester, gpa);

            total_points += semester_points;
            total_credits += semester_credits;
        }

        if(total_credits > 0)
        {
            double cgpa = total_points / total_credits;

            printf("\nFinal CGPA = %.2f\n", cgpa);
        }
        else
        {
            printf("No subjects entered!\n");
        }

        YYACCEPT;
    }

    ;

%%

void yyerror(const char *s)
{
    printf("Error: %s\n", s);
}

int main()
{
    printf("===== CGPA CALCULATOR =====\n");

    printf("\n1. Add subject\n");
    printf("2. Next semester\n");
    printf("3. Finish\n");

    yyparse();

    return 0;
}
```

## SAMPLE INPUT

```text
1
A 4
1
B+ 3
2
1
O 3
3
```

## OUTPUT

```text
===== CGPA CALCULATOR =====

Subject added successfully!
Subject added successfully!

Semester 1 GPA = 7.57

Subject added successfully!

Semester 2 GPA = 10.00

Final CGPA = 8.30
```

### Output Screenshot

<!-- Insert your terminal execution screenshot below -->

<img width="1185" height="320" alt="image" src="https://github.com/user-attachments/assets/1f95d933-db73-4d5a-8e87-5feb79fcd14a" />
<img width="977" height="307" alt="image" src="https://github.com/user-attachments/assets/16a63f93-8ca6-4d5a-bb70-8fe488587f98" />
<img width="847" height="282" alt="image" src="https://github.com/user-attachments/assets/d27cb4d5-8bc6-49cd-822d-966abf1ce078" />


## RESULT

Thus, the menu-driven CGPA Calculator was successfully implemented using Flex and Bison. The program recognizes grades, credits, and menu options, calculates the GPA for individual semesters, and computes the final CGPA successfully.

---

## COMPILATION AND EXECUTION

Execute the following commands in the terminal:

**Step 1: Generate the Bison parser**

```bash
bison -d cgpa.y
```

**Step 2: Generate the Flex scanner**

```bash
flex cgpa.l
```

**Step 3: Compile the generated C files**

```bash
gcc cgpa.tab.c lex.yy.c -o cgpa
```

**Step 4: Execute the program**

```bash
./cgpa
```

## TECHNOLOGIES USED

- Flex – Lexical Analyzer
- Bison – Parser Generator
- C Programming Language
- GCC Compiler
- GitHub Codespaces

