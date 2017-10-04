## PROBLEM STATEMENT
humourme is a website for Comedians their critics and Job Posters. It is a one stop destination for Comedians where they can display their material, get it reviewed by critics and find a job.
Using this website Comedians can create a portfolio, to which they can upload videos, images and posts. Critics can review this material and Job posters can post jobs. Comedians can apply to these jobs and Job posters can select from the list of applied comedians by checking their critiques.

## HIGH LEVEL SOLUTION
There are 3 types of users, Comedians, Critics and Job Posters.

#### 1.	Comedian:
* A comedian has a profile, portfolio and critiques.
* A profile contains generic information about the comedian.
* A portfolio can contain videos, images and articles.
* A comedian can comment on content (portfolio as well as videos, images and posts in the portfolio) created by comedians.
* A comedian can perform CRUD operations on the portfolio and all its contents.
* Critiques are reviews that critics have written about the ccomedian.
* A comedian can view and apply to a job.
* A comedian can view his/her critiques.
* A comedian can message all users.

#### 2.	Critic:
* A critic has a profile and critiques.
* A profile contains generic information about the critic.
* Critiques are the reviews that the critic has posted.
* Critics can view the jobs posted by a Job Poster.
* A critic can comment on content created by comedians.
* A critic can message all users.

#### 3.	Job Poster:
* A job poster has a profile and jobs.
* A profile contains generic information about the Jon Poster.
* Jobs are the list off jobs that the Job Poster has posted.
* Job Poster can perform CRUD operations on a Job.
* Job Poster can view the list of comedians that have applied for a job posted by the Job Poster.
* Job Poster can view critiques of a Comedian.
* Job Poster can view critiques made by a critic.
* Job Poster can comment on content created by comedians.
* A Job Poster can message all users.

## DOMAIN OBJECTS
1. Profile (Profile contains every other domain object, Profile has a param Rating, every domain object contributes towards it, thus the 2 relations between profile and every other domain object)
2. Critiques
3. Job Posting
4. Portfolio
5. Videos
6. Images
7. Posts

## USERS
1. Comedian
2. Critic
3. Job Poster
4. Anonymous
5. Admin

## GOALS
#### 1.	Comedian:
* CRUD operations on Portfolio, Video, Image, Post
* View critiques
* View and Apply for a Job
* Message other users
* Comment

#### 2.	Critic:
* View Portfolio, Video, Image, Post
* CRUD operations on critiques
* View Job
* Message other users
* Comment

#### 3.	Job Poster:
* View Portfolio, Video, Image, Post
* View critiques
* CRUD operations on Job
* View list of applicants to a Job
* Message other users
* Comment

## RELATION BETWEEN USERS
#### 1.	Comedian and Critic:
* Views Critic’s Critiques
* Message Critic

#### 2.	Critic and Comedian:
* Views Comedian’s Portfolio, Video, Image, Post
* View Comedian’s Critiques
* Message Comedian

#### 3.	Comedian and Job Poster:
* View and Apply for Jobs posted by Job Poster
* Message Job Poster

#### 4.	Job Poster and Comedian:
* Views Comedian’s Portfolio, Video, Image, Post
* View Comedian’s Critiques
* Message Comedian

#### 5.	Critic and Job Poster:
* View Jobs posted by Job Poster
* Message Job Poster

#### 6.	Job Poster and Critic:
* View Critic’s Critiques
* Message Critic

## RELATION BETWEEN USERS AND DOMAIN OBJECTS
#### 1.	Relation between Comedian and Domain Objects:
* CRUD operation on Profile
* CRUD operations and comments on Portfolio, Videos, Images, Posts
* Views Critiques
* Views and Applies for Jobs

#### 2.	Relation between Critic and Domain Objects:
* CRUD operations on Profile
* Views and comments on Portfolio, Videos, Images, Posts
* CRUD operations on Critiques
* Views Jobs

#### 3.	Relation between Job Poster and Domain Objects:
* CRUD operations on Profile
* Views and comments on Portfolio, Videos, Images, Posts
* Views Critiques
* CRUD operations on Jobs
* Views lists of Job Applicants

## RELATIONS BETWEEN DOMAIN OBJECTS
1. Job is part of Profile
2. Job contributes towards Profile Score
3. Critiques are part of Profile
4. Critiques contribute towards Profile Score
5. Portfolio is part of Profile
6. Portfolio contributes towards Profile Score
7. Portfolio contains Videos, Images and Posts