---
sidebar_position: 6
---

# Courses

## Courses page

`/course/index.php` and every category page have a search field, sorting and filters for subject, level, price, teacher and topic (course tags).

![Courses page](img/unibluvo-courses.jpg)

## Course page

Every course has a detail page at `/course/info.php?id=…` that visitors can open, with price, facts, content, teachers, questions and the ways to enrol. The price comes from the enrolment methods of the course, for example **Enrolment on payment**. A course that nobody can join by themselves shows no price and no enrol button.

![Course page](img/unibluvo-course-page.jpg)

## Course fields

Create the fields you want under **Site administration › Courses › Course custom fields**. The short name must be the one below. A field that a course leaves empty is not shown.

| Short name | Type | Shown as |
|---|---|---|
| `level` | Dropdown menu | Filter, card and facts |
| `label` | Short text | Small label such as "New" |
| `duration` | Short text | Length |
| `effort` | Short text | Study time |
| `language` | Short text | Language |
| `rating` | Short text | Rating |
| `certificate` | Checkbox | Facts and a sample certificate |
| `about` | Text area | About this course |
| `outcomes` | Text area | What you will learn, one item per line |
| `requirements` | Text area | What you need, one item per line |
| `faq` | Text area | Questions and answers: a line that ends with "?" is a question, the text below it is the answer |
| `introvideo` | Short text | Address of a video on YouTube or Vimeo, or of a video file |

A certificate that learners receive needs a certificate plugin of your choice.

![Course custom fields](img/unibluvo-course-fields.jpg)

## Banner and teacher profile

Under **Site administration › Plugins › Local plugins › Moon Framework**:

* **Header of the course detail page**: colour, course photo or large video.
* **Teacher profile on course pages**: shows the description from the teacher's profile to everybody, also to visitors.

![Moon Framework settings](img/unibluvo-moon-settings.jpg)

## Learning page

The page of a course shows the progress of the learner, a button to the next lesson, and the course index, dates, facts and teacher beside the lessons. Progress counts the activities with completion tracking, so turn on completion in the course to see it.

![Learning page](img/unibluvo-learning-page.jpg)
