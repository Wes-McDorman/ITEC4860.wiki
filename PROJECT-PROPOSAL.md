##Project Team
All members have varying degrees of JavaScript experience.

- Wes McDorman (Coding, Project Management)  
> Wes would like to learn to be close to the code and become better at programming. Wes is familiar with AJAX and jQuery, but only a small amount; he would like to learn more.  

- Dale Burke (Coding, Project Management)  
> Dale has a fair amount of experience with HTML/CSS, and would like to gain more familiarity with JavaScript through a hands-on project. Dale sees developing a Chrome extension as a great learning opportunity involving practically applicable skills.  

- Matthew Thompson (Coding, Testing)  
> Matt is interested in developing his skills in QA and testing on a JavaScript-based project. He will be using Jasmine for the system testing of this project.  
  
##Alternate Team(s)
TEAM 1: Wes (Coding, Project Management), Dale (Coding, Project Management), Matt (Coding, Testing)  
TEAM 2: Wes (Coding, Project Management), Dale (Coding, Testing)  
TEAM 3: Wes (Coding, Project Management), Matt (Coding, Testing)  
  
##Project Overview
Chrome extension for GGC Banner. Displays inline RateMyProfessor statistics for associated faculty members when appropriate page is loaded. Intended to reduce student time spent when attempting to match RateMyProfessor statistics with names. A general opinion survey of 3 classrooms suggests a moderate likelihood of adoption by GGC students.  
  
##Project Goals
Team members hope to gain a better grasp of JavaScript, Google Chrome extension development, and QA activities over the course of this project. A functioning final product will be presented at CREATE prior to the end of the semester.  
  
##Development
- [Cloud9](https://c9.io/) will be utilized as our primary IDE, in concert with GitHub ([this repository](https://github.com/Wes-McDorman/ITEC4860))  
- Project will primarily be coded in JavaScript, utilizing the jQuery library  
- Similar projects, namely [ASU Professor Ratings](http://asuprofessorratings.com/) and [W&M RateMyProfessor](https://github.com/newOnahtaN/WMRateMyProfessorChromeExtension) may be used for guidance as to how this project might be structured  
- [RMP-API](https://www.npmjs.com/package/rmp-api) will be implemented to fetch instructor information from [RateMyProfessors](https://www.ratemyprofessors.com/)  
- Code will be documented to an acceptable standard, with additional documentation to be published on [this wiki](https://github.com/Wes-McDorman/ITEC4860/wiki)  
- Final project may be distributed on the [Chrome Web Store](https://chrome.google.com/webstore/category/extensions); barring this, project will be distributed on a GitHub Pages site associated with this repository  
  
##Data Structure / Architecture
Project is composed of two components: the client-side extension, and the web server.  
  
The client-side extension is responsible for gathering professor names and submitting a request for processing (retrieving information) to the server. Instructor names will be compiled and sent (likely as a JSON string) to our server, which generates a (JSON) reply. Information contained within the reply is then parsed and placed in the appropriate (generated) cells of the table, to be viewed by the user.  
  
The web server will be running Node.js, and include the RMP-API package. It will be responsible for processing requests made by the extension, which entails the retrieval of relevant professor information from RateMyProfessors and the construction of a formatted reply, to be processed client-side.

Data transmission generally follows the AJAX model. The base project requires no data persistence. However, future iterations may include some data caching (JSON files) to improve performance.  
  
##Features
- Basic version will display inline ratings next to associated faculty names in GGC Banner  
- Future versions include styled and colorized ratings for easy identification, roll-over detail statistics, and link to original content on RateMyProfessors  
- Additional features may include a user-defined sort  
  
##Project Mock-up (BASIC)
![Mock-up](http://dburkeggc.github.io/pictures/Mockup.png)  
  
##Testing
- Testing will take place from the earliest available opportunity until project completion  
- Jasmine will be used as the primary testing framework
- Alpha and beta testing (at STaRS) will be performed (when applicable), using student volunteers
  
##Timeline (SUBJECT TO CHANGE)
- Jan 30: Development environment established, basic research on Chrome extensions
- Feb 6: Continue research on relevant JavaScript techniques, establishment of basic project framework, testing framework set up for future use  
- Feb 13: Prototype and test minimal project functionality (page editing)  
- Feb 20: Attempt integration of RMP-API  
- Feb 27 & 6: Integration of RMP-API, basic testing  
- Mar 13: Refinement (cell colorization), testing & debugging  
- Mar 20 & 27: Additional CSS styling, modify functionality (pop-up display)  
- Apr 3: Testing & debugging  
- Apr 11: STaRS student testing, compile feedback & suggestions  
- Apr 17: Adjust project based on feedback  
- Apr 24: Project finalization  