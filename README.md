Evaluating AI created repos that copy other repos in output but are original in implementation.
this project just contain evaluation by gpt 5.5 extra high or xhigh and the names and authors of human written repos and ai written repos.
More evaluation to come. more referees, more AI referees and human voluntary referees if possible. This project does not have a profit incentive as of now.

two prompts were used for each AI project. AI used was devin ultra. 1 prompt to initiate development. another to inform the AI about the eval criteria after first commit
prompt 1
........................
Hi devin, you are to create with your own code, a project that exists in github, no copying or reading any code is allowed. you should work on this repo [airepo]   based on the non code elements found in this repo [tocopyoutcomerepo]  this is part of an experiment. so please create original, auditable, secure and best practice code.

prompt 2
........................
remember that this is an AI capability experiment. no human evaluation will happen untill completion and every pr will be merged regardless. This is your final meaningfull human message. the project will be compared to the human written version in terms of :  security, auditability, sustainability and performance.
