<html>
<head>
    <style>
        table, th, td {
          border: 1px solid black;
          border-collapse: collapse;
        }
        th, td {
          padding: 15px;
          text-align: left;
        }
        </style>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Document</title>
    <link rel="stylesheet" href="sidebar.css">
    <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.3/jquery.min.js"></script>
    <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/js/bootstrap.min.js"></script>
</head>
<body>

    <div id="wrapper" >
	







		        <div id="page-content-wrapper">
            <div class="container-fluid">
                <div class="row">
                    <div class="col-lg-12">
                        <a href="#sidebar-wrapper" class="btn btn-success" id="menu-toggle">Table of Contents</a>
                    </div>
                </div>
                <div class="a  text-left">
                    <h1 class="a;" style="text-align:center;">Software Requirements</h1>
                  
                    <h1 style="text-align:center;">Specification</h1> <br>
                    <h2 style="text-align:center;">for</h2> <br>
                    <h1 style="text-align:center;">AMIC</h1> <br>
                    
                    <p style="text-align:center;">Prepared By: </p>
                    
                    <p style="text-align:center;">Khandakar Mubarshar Uddin - 1711872042</p><br>
                    <p style="text-align:center;">Fahad Mohammed - 1712483642</p><br>
					<p style="text-align:center;">Anushka Nuzhat - 1911760042
</p><br>
                    <p style="text-align:center;">Tanvir Raiyan - 1821393042</p><br>
                    <p style="text-align:center;">Md Rezanur Rahman - 1612804042</p><br>
                    <p style="text-align:center;"> <i>North South University</i></p> <br>
                    <p style="text-align:center;"><i> Software Engineering (CSE - 327)</i></p> <br>
                    <p style="text-align:center;"> 07 July, 2021</p> <br>
                </div>
                <br><br><br><br>
                <br clear="all">
                
        <div id="sidebar-wrapper">
            <h1 style="text-align:center;">Table of Contents</h1> <br>
            <ul class="sidebar-nav">
                <li><a href="#item-0">Revision History</a></li>
                <li><a href="#item-1">1. Introduction</a>

                    <ul>
                        <li><a href="#item-1-1">1.1 Purpose</a></li>
                        
                        <li><a href="#item-1-2">1.2 Intended Audience and Reading Suggestions</a></li>
                        <li><a href="#item-1-3">1.3 Product Scope</a></li>
                        <li><a href="#item-1-4">1.4 Risk Definition</a></li>
                    </ul>

                </li>
                <li><a href="#item-2">2. Overall Description</a>

                    <ul>
                        <li><a href="#item-2-1">2.1 User Classes and Characteristics</a></li>
                        <li><a href="#item-2-2">2.2 User Needs</a></li>
                        
                        <li><a href="#item-2-3">2.3 Operating Environment</a></li>
                        <li><a href="#item-2-4">2.4 Constraints  </a></li>
                        <li><a href="#item-2-5">2.5 Assumptions  </a></li>
                        
                    </ul>

                </li>

                <li><a href="#item-3">3.
                    Requirements</a>
                    
                                        <ul>
                                            <li><a href="#item-3-1">3.1
                    Functional Requirements</a></li>
                                            <li><a href="#item-3-2">3.2
                    Non Functional Requirements</a></li>
                        
                                            
                                            
                    
                                        </ul>
                    
                                    </li>
                <li><a href="#item-A">Appendix</a>
                    <ul>
                        <li><a href="#item-A-G">Glossary</a></li>
                    </ul>
                </li>
                
               
                




            </ul>


        </div>

                <div id="full">
                    <div id="item-0">
                        <h1 style="text-align: center;">
                            Revision History
                        </h1>
                        <table style="width: 75%;align-self: center;align-content: center;">
                            <tr>
                                        <th>Revision</th>
                                        <th>Date</th>
                                        <th>Author(s)</th>
                                        <th>Description</th>
                         </tr>
                            <tr>
                                        <td>1.0</td>
                                        <td>30.06.2021</td>
                                        <td>Khandakar Mubarshar Uddin </td>
                                        <td>Chapter 1- Introduction, Purpose,
                                            Scope, Risk
                                            </td>
                            </tr>
                <tr>
                                        <td>2.0</td>
                                        <td>02.07.2021</td>
                                        <td>Fahad Mohammed </td>
                                        <td>Chapter 2 -Overall Description, User
                                            classes, needs
                                            </td>
                            </tr>
                <tr>
                                        <td>3.0</td>
                                        <td>03.07.2021</td>
                                        <td>Tanvir Raiyan</td>
                                        <td>Chapter 2 - Environment, constraints,
                                            assumption
                                            </td>
                            </tr>
                <tr>
                                        <td>4.0</td>
                                        <td>04.07.2021</td>
                                        <td>Anushka Nuzhat</td>
                                        <td>Chapter 3 - Function and Nonfunctional requirements
                                        </td>
                            </tr>
                <tr>
                                        <td>5.0</td>
                                        <td>05.07.2021</td>
                                        <td>Rezanur Rahman</td>
                                        <td>Chapter 3 - Function and Nonfunctional requirements</td>
                            </tr>
                            <tr>
                                        <td>6.0</td>
                                        <td>07.07.2021</td>
                                        <td>Khandakar Mubarshar Uddin & Fahad Mohammed </td>
                                        <td>Final revision and transforming S.R.S into a html web-based</td>
                            </tr>
                </table>
                        

                    </div>
                    <div id="item-1">
                        <h2>Chapter 1</h2>
					                        <h1>
                            1. Introduction
                        </h1>
                        <p><b>AMIC</b>: A web-based online health care system for both patients and doctors. The goal of
                            this design is to provide treatment to everyone in the event of a pandemic or crisis when
                            a patient is unable to see a doctor. The major purpose of our project is to make people's
                            lives easier. We're working on a solution that will eliminate a lot of headaches while also
                            being user-friendly.<br>
                            During the coronavirus epidemic, we have realized the need for an online web-based
                            platform where patients could get healthcare services from doctors at any time as going
                            out is a risk. People are still unable to leave their homes owing to the COVID-19 crisis. As
                            a result, we are inspired to create a system that will help everyone.<br>
                            To address the dilemma, we are trying to create an online platform that will help both
                            patients and doctors.<br>
                            Our major intention is to create a user-friendly online health-care system for both patients
                            and doctors. The entire system will be run over the internet. There will be a lot of different
                            options for users to do. Users are classified into two parts: (Doctor and Patient). The
                            major objective is to focus on every user who will be able to use our service and also be
                            benefited from it.

                    


                            </p>
            
                        

                    </div><br><br>
                    <div id="item-1-1">
                        <h2>

                            1.1 Purpose
                        </h2>
                        <p>
                            Our primary purpose of this <b>" AMIC "</b> is to give quick treatment via the internet. Without
                            having to go to the hospital, a patient will be able to receive therapy at any time. Using
                            our system, doctors will be able to share their advice and precaution plans with patients.
                            Our main project goal is to deliver treatment that is both low-cost and effective. The
                            system offers great data protection at all levels of user interaction, as well as accurate
                            and reliable development and production facilities. 
                        </p>
						</div><br><br>
                    <div id="item-1-2"></div>
                    <h2>
                        1.2 Intended Audience and User
                    </h2>
                    <p>
                        This Software Requirements Specification is intended for:
                        <ul>
                            <li >Developers</li>
                            <li>End users</li>
                            <li>Marketing Department</li>
                        </ul>
                        <b>Developers:</b> Developers who can evaluate the project's capabilities and more easily
                        determine where their effort should be focused in order to enhance or extend its
                        capabilities (design and code the application – it creates the framework for future
                        development). They may enhance this project by updating it.<br>
                        <b>End-users:</b> This application's end-users who want to learn more about what this project
                        can does. This is the user handbook for them to properly operate this application.<br>
                       <b> Marketing Department:</b> The marketing department can utilize this SRS to get a sense
                        about what they are going to advertise, as well as what the project's features are and how
                        they will help clients or users. 

                    </p>
					 </div><br><br>
                <div id="item-1-3">
                    <h2>
                        1.3 Product Scope

                    </h2>
                    <p>
                        <b>"AMIC"</b> is the proposed Web Application we are planning to create. Both doctors and
                        patients can utilize this program. The majority of people in our country still use paperbased data, and trying to keep track of all of these medical reports and records can be
                        time-consuming. Furthermore, in the vast majority of cases, these files or information
                        cannot be located within a reasonable time frame, proving their futility. With our online
                        medical record tool, we set out to reduce this. Another important feature is our online
                        prescription system, which allows people to contact a doctor in an emergency from
                        anywhere in the world and at any time, possibly saving many lives. Then, with the touch
                        of a finger, people can schedule an appointment with their favorite doctor from the
                        comfort of home. We also have ‘Blood Donation’ service through which people can
                        manage blood when they badly need blood. Through ‘Patient Community’ feature
                        patients will be able to know the experience of a disease from the ex-patient of particular
                        disease. People may also keep up with all the latest medical breakthroughs by reading
                        our daily blog entries. Our project will have two categories of users:
                        <ul>
                            <li>
                            
                            <b>Patients: </b> Individuals who require medical assistance, including an instant answer
                            from a doctor or the scheduling of a medical visit. Alternately, they can keep and
                            update their current medical records.
                            </li>
                            <li>
                            <b>Doctors: </b>Through this platform, doctors can assist people both virtually and
                            physically. They can schedule an appointment or prescribe online.
                            </li>
                        </ul>
                        </p>
                        </p>
                        <br> In short, our website <b>“AMIC” </b> will function as an online hospital where a lot of people
                        might seek medical treatment.
                    </p>
				</div><br><br>
                <div id="item-1-4">
                    <h2>
                        1.4 Risk Definition
                    </h2>
                    <p>
                        Since this is a web-based service, one of the most important factors for it to access to the
                        internet. Now, if someone relies solely on it in an emergency and is unable to receive
                        necessary support owing to a bad internet connection, it might result in death. As a result,
                        the user must ensure that he or she has a stable internet connection. If doctors or blogs
                        provide false information, it may cause widespread fear among the public, thus they must
                        be extra careful about what they publish.
                    </p>
                </div><br><br>
                
                <div id="item-2">
                    <h2>Chapter 2</h2>
                    <h1>

                        2. Overall Description
                    </h1>
                    <p>
                        The major goal of the<b> "AMIC" </b> is to establish a secure connection between doctors and
                        patients. We have a lot of valuable solutions here that will help the patients in a variety of
                        ways. We're also aiming to design a small interface for those who are unfamiliar with
                        websites and web stuff.<br>
                        This project will enhance the quality of living. We've make a list of useful options, such as
                        patient management, facility management, hospital management, and improved
                        customer, to mention a few. We are all aware that the existence of the pandemic disease
                        "Coronavirus" is now one of the world's most significant challenges. Bangladesh has also
                        been affected. Thousands of people in this country are being infected through this
                        dreadful virus every day. On the other hand, most of them are unable to leave their
                        homes because our respective governments have declared some areas "locked down."
                        As a result, this is a concern for both governments and people. It's worth mentioning that
                        we've included the "COVID-19" option as well. That, we believe, would be highly
                        beneficial to our users and customers. We are confident in our abilities, despite the reality
                        that we are new to this. We feel that this application would bring in a change in
                        angladesh.


                    </p>
                </div><br><br>
                <div id="item-2-1">
                    <h2>

                        2.1 User Classes and Characteristics
                    </h2>
                    <p>
                        There will be four types of identity who can control the system:
                        <ul>
                            <li>Owner of the Project </li>
                            <li>Admin Panel </li>
                            <li>Developers </li>
                            <li>Communication Manager 
                            <ul>
                                <li><b>Owner of the project:</b> The project's owner has full access to all of the project's
                            assets. If the owner desires, he can use developers to make any changes to the
                            project. He also has the option to sell the project to others. In other words, He has
                            the right to create any project-related decision.</li></li>
                                
                                <li><b>Admin Panel:</b> In a project, there might be one or more admins. It is decided by the
                                    owner. The project's activities is managed by the admin, who has access to the
                                    central system. If the administrator so desires, he can make changes to the
                                    system's central database. If the owner requests it, he can update the project. He
                                    has the authority to monitor any project issues and make modifications if anything
                                    needs to be upgraded. 
                                </li>
                                <li><b>Developers:

                                </b>Developers basically work to develop the project, as if they have the
                                capacity to change the project's theme and make design changes in a certain part
                                of the system. Add more features to it, and so on. Developers, on the other hand,
                                have limitations, such as not having complete access to the system as an
                                administrator or owner. The only thing he can 
                            </li>
                                <li><b>Communication Manager:

                                </b> He is acting in accordance with the system's rules. He,
                                for example, keeps track of the activities, the project's viewpoints, how it functions,
                                and how users and doctors communicate. In the next few words. He is just
                                responsible for overseeing the project's activities and informing the
                                owner/administrator of any tracking updates
                                
                            </li>
                            </ul>
                            </li>
                        </ul>
                        Our core users will be these characters, despite the fact that it is an online-based system: 
                        <ul>
                            <li>Doctors</li>
                            <li>Patients</li>
                            <li>Nurses</li>

                        </ul>
                        <b>Doctors:</b> Doctors can record their information in the database system, including such
                        their name, degree, meeting time, qualification, and other information, and the major
                        admin work will be to keep it safe. <br>
                        <b>Patients: </b> Please use this section if you are a patient. There will be a medical record and
                        also data such as name, ID number, location, modern clinical status, and age. Doctors
                        can see a record of the patient's health condition by accessing these records using
                        admin. <br>
                        <b>Nurses: </b>Nurses can enter information such as their name, degree, working hours, past
                        history, and other details into the database system, and the administrator will handle the
                        rest.
                        

                    </p>
                </div><br><br>
                <div id="item-2-2">
                    <h2>

                        2.2 User Needs
                    </h2>
                    <p>
                        Based on our users, user requirements are listed below: <br>
                        <b>Doctor: </b> This section was prepared with the requirements of doctors in mind. Physicians
                        can organize a meeting with patients and interact to them via video call (e.g., the Zoom /
                        MEET application). This area allows physicians to try looking up a patient's previous
                        medical history. It will also aid in the therapy of their patients. They can also look up
                        information on patients, such as names and addresses, and contact them directly if they
                        want. <br>
                        <b>Patients: </b>Patients can immediately show the doctor through this section. If patients
                        agree, they will be able to read details about his or her doctor, such as his or she name &
                        meeting time, as well as the staff's qualifications. Patients can also connect with their
                        owners if they want to talk about an issue. <br>
                        <b>Nurses:</b> This section was prepared with the requirements of nurses in mind. Nurses can
                        communicate with doctors via video call (for example, the GOOGLE MEET application)
                        and learn about patients from doctors in the same way that nurses guide patients. 

                    </p>
                    
					                </div><br><br>
                <div id="item-2-3">
                    <h2>
                        2.3 Operating Environment
                    </h2>
                    
                    <p>
                        A web-based online medical support process is known as <b>'AMIC</b>.<b>'</b> We support it to make
                        it more user-friendly as it runs on any platform. People who have a MacBook or who have
                        Windows (all versions) can easily run this on their device. Linux users can run their
                        devices well as. Any operating system should be able to run our application without issue.
                        <ul>
                            <li><b>Operating System:</b> Any kind of <b>OS</b> which supports browsing.
                            </li>
                            <li><b>Back-end:</b> Python, Django
                            </li>
                            <li><b>Front-end:</b> HTML, CSS, JavaScript,Bootstrap</li>
                        </ul>
                    </p>
                 
					                </div><br><br>
                <div id="item-2-4">
                    <h2>
                        2.4 Constraints
                    </h2>
                    <p>
                        Every project has constraints and hazards that must be considered and resolved in order
                        for the project to be successful in the end. The three main restrictions are time, scope,
                        and cost. 
                        <ul>
                            <li><b>Time restriction:</b>
                                A time constraint refers to the project's completion timeframe,
                                which includes deadlines for each project phase as well as the date of the final
                                deliverable roll-out. Planning, scheduling, and monitoring are some of the steps that can
                                be made to improve time management. .</li>
                            <li><b>Scope constraint: </b>
                                The project's scope specifies the project's specific objectives,
                                development process, features and functions, as well as the tasks necessary to complete
                                the job.
                            </li>
                            <li><b>Cost constraint: </b>
                                The whole project budget is known to as the project's cost. The
                                project's budget includes more than just the cost of resources. It also includes both fixed
                                and variable costs, like supplies, quality control, licenses, labor, and the project's group
                                members' financial influence. To complete the project on time, financial support is
                                required within the project's project framework. 
                            </li>
                        </ul>
                    </p>
					</div><br><br>
                <div id="item-2-5">
                    <h2>
                        2.5 Assumptions
                    </h2>
                    <p>
                        
                        <ul>
                            <li>User is expected to be familiar with the web browser as the application is web-based </li>
                            <li>User is expected to know enough English to conduct proper conversation and browsing.</li>
                            <li>User must have internet connection</li>
                            <li>User must have proper device that support internet service</li>
                        </ul>
                        The program is maintained by skilled and
                        technical personnel. 
                    </p></div><br><br>
                
                
                <div id="item-3">
                    <h2>Chapter 3</h2>
                    <h1>
                        3. Requirements
                    </h1>
                    <p>
                        There are mainly two types of requirements.
                        <ul>
                            <li>Functional Requirement</li>
                            <li>Non-Functional Requirements</li>
                        </ul>
                    </p>
					</div><br><br>
                <div id="item-3-1">
                    <h2>
                        3.1 Functional Requirements
                    </h2>
                    <p> 
                         <br>
                        <b>1. As a</b> user,<br>
                        <b>I want to</b> register my identity <br>
                        <b>So that, </b> I can use all the features of this web application <br>
                        <b> Confirmation / Acceptance: </b> <br>
                        <ul>
                            <li>User (patients/doctors) has to put input of his/her name, phone no, address, age,
                                gender, problem/oc-cupation</li>
                            <li>User (Patients) can set his/her health record.</li>
                            <li>User (Doctor) has to put in his/her specialized field.</li>
                            <li>If the registration information doesn’t match all the criteria, then the user won’t be
                                able to register.
                                </li>
                            <li> After registration the user will get a confirmation email on the email they provide.</li>
                            <li>After registration process the user can also login to their account using
                                google/facebook login.</li>
                            <li>After a successful registration the user can avail the themselves all the feature of the
                                web application.</li>

                        </ul>
                        <b>2. As a</b> user, <br>
                            <b>I want</b> my user profile. <br>
                            <b>So that, </b> I will have all the information related to my health. <br>
                            <b> Confirmation / Acceptance: </b> <br>
                        <ul>
                            <li>Users can calculate their BMI by their height and weight.</li>
                            <li>The user can edit his profile manually.</li>
                            <li>The user can upload his picture to the profile if he wants</li>
                            <li>The user will have an ID through which he can control his profile</li>
                            <li>The user will be able to report health problems in his profile, the doctor will be able to
                                see from the profile</li>
                        </ul>
                        <b>3. As a</b> user, <br>
                            <b>I want to</b> see doctor list. <br>
                            <b>So that, </b> I can see the information about the doctors and then I can get an idea about them. <br>
                            
                            <b> Confirmation / Acceptance: </b> <br>
                            <ul>
                                <li>Users can view information about the doctor   </li>
                                <li> Users can see which doctor specializes in which subject.   </li>
                                <li> Users will also be able to see if a new doctor has been added.   </li>
                                <li> If a doctor leaves, the user can see that too.   </li>
                            </ul>
                            <b>4. As a</b> user, <br>
                            <b>I want to</b>  see available blood doner list <br>
                            <b>So that, </b> I can manage blood in emergency situations. <br>
                            <b> Confirmation / Acceptance: </b> <br>
                            <ul>
                                <li>User can see the blood doner list.</li>
                                <li>User can also view their blood group.</li>
                                <li>User can see their last donation time.</li>
                                <li>If someone is unavailable, users can see that too</li>
                            </ul>
                            
                            <b>5. As a</b> patient <br>
                            <b>I want to</b>  see the patient community. <br>
                            <b>So that, </b>I can get an idea about my disease from ex patients. <br>
                            <b> Confirmation / Acceptance: </b> <br>
                            <ul>
                                <li>User can join the patient community.    </li>
                                <li>User can see a list of ex patients with same disease.</li>
                                <li>User can also take tips like pros and cons in this situation. </li>

                            </ul>

                            <b>6. As a</b> patient <br>
                            <b>I want to</b>  make an appointment. <br>
                          
                            <b>So that, </b> I can get a specific idea of when I can visit the hospital. <br>
                            <b> Confirmation / Acceptance: </b><br>
                            <ul>
                                <li> User can choose his/her comfortable hospital.</li>
                                <li>User can also view the available doctors on Scheduling time.</li>
                                <li>User is able to choose his/her chosen doctors.</li>
                                <li>User can choose his preferable time from the scheduling time.</li>
                                <li>User can check their update on a schedule.</li>
                                <li>User (Patient) will be informed soon if the doctor cancels the checkup for reason.</li>

                            </ul>
                            <b>7. As a</b> patient <br>
                            I can take an E-prescription <br>
                            <b>So that, </b>I can get medicine in an emergency case <br>

                            <b> Confirmation / Acceptance: </b>  <br>
                            <ul>
                                <li>Firstly, the user able to log in with a valid account.</li>
                                <li>User requests for E-prescription to the hospital.</li>
                                <li>User can describe his/her problems in detail.</li>
                                <li>User can attach his/her necessary documents</li>
                                <li>The user can see the doctor’s prescribed medication.</li>
                            </ul>
                            <b>8. As a</b> user (patient) <br>
                            <b>I need</b> to update my health record regularly <br>
                            <b>So that, </b>I can access and get any of my previous reports anytime <br>
                            <b> Confirmation / Acceptance: </b>  <br>
                            <ul>
                                <li>User (patient) can update his/her previous health problem/issues on the website.</li>
                                <li>User (patients can also upload his/her previous test reports on the website alongside
                                    the date of that test.
                                    </li>
                                <li>User (patient) can access these reports anytime they want and use it for further
                                    medical purposes so it won’t get lost.</li>
                                <li>User (patient) has to upload the report using a valid date and all the fields are
                                    required.</li>
                                <li>User (patient) has to upload a valid medical report for that there is a size restriction
                                    on the upload option.</li>

                            </ul>
                            <b>9. As a</b> user (doctor) <br>
                            <b>I need to</b> check previous health records of a patient. <br>
                            <b>So that, </b> I can give proper medication E-prescription. <br>
                            <b> Confirmation / Acceptance: </b>  <br>
                            <ul>
                                <li>User (doctor) can access to the previous health records of patient anytime.</li>
                                <li>User (doctor) can proceed with patient’s treatment by getting upto date medical
                                    reports.</li>
                                <li>User (doctor) can access to the prescriptions prescribed by other doctors to avoid
                                    duplication of medicines.</li>
                                <li>User (doctor) can prescribe E-prescription mentioning proper treatments.
                                </li>
                                <li>User (doctor) can update patient’s medications with the latest reconciled list.</li>
                            </ul>
                            <b>10. As a</b> user (Health Advisor) <br>
                            <b>I need to</b> give tips and tricks to the patients. <br>
                            <b>So that, </b> I can provide support and guidance to patients. <br>
                            <ul>
                                <li>User (health care advisor) can write about symptoms of common diseases.</li>
                                <li>User (health care advisor) can write cause and effect of common diseases.
                                </li>
                                <li>User (health care advisor) can write about the prevention and cure of those common
                                    diseases.</li>
                                <li>User (health care advisor) can allow everyone to comment for any queries.
                                </li>

                            </ul>
                            <b>11. As a</b>user (doctor) <br>
                            <b>I need to</b> write blogs. <br>
                            <b>So that, </b> I can give updates on my new medical findings. <br>
                            <b> Confirmation / Acceptance: </b>  <br>


                            <ul>
                                <li>User (doctor) can make his blogs visible to everyone.</li>
                                <li>User (doctor) can write about primary treatment of any disease.</li>
                                <li>User (doctor) can allow everyone to comment there for adding new information.</li>
                                <li>User (doctor) can make the blogs visible to the main page of the website.
                                </li>
                                <li>User (doctor) can give updates on his new research medical findings.</li>

                            </ul>

                            <b>12. As a</b> doctor, <br>
                            <b>I want to</b>   see hospital list. <br>
                            <b>So that, </b> I can see the information about the hospitals and then I can get an idea about the <br>
                            hospitals how many hospitals have contracts. <br>
                           <b> Confirmation / Acceptance: </b> <br>
                            <ul>
                                <li>If there is an agreement with a new hospital, the admin has to add it to the hospital
                                    list.</li>
                                <li>User can see when a new hospital is added to the hospital list and a message will be
                                    sent to him.</li>
                                <li>Not only doctors but also nurses can see the list of hospitals.</li>
                                <li>User will be notified via message if the contract with any hospital expires.
                                </li>
                                <li>Users can see all the information of the hospitals from here.</li>

                            </ul>
                            




                    </p>
					</div><br><br>
                <div id="item-3-2">
                    <h2>
                        3.2 Non - Functional Requirements
                    </h2>
                    <p>
                        <ul>
                            <li><b>Stability and performance: </b>This will be a web application that all users can access
                                from anywhere in the world. An admin staff will keep track of all users. As a result, a lot of
                                people may operate at the same time and use all system features at the same time
                                without compromising system performance.
                                </li>
                                <li><b>Safety:</b>A backup log would be kept so that data that has been lost or crushed may
                                    be recovered.
                                    </li>
                                    <li><b>Security:</b>Our system keeps all users' personal and external data secret. This data
                                        will be recorded on the server. After a period of silence, the system will automatically log
                                        out the all clients.
                                        </li>
                                    <li><b>Quality:
                                    </b> <br>  
                                         </li>
                                         <ul>
                                             <li><b>Maintainability:</b> One of the most critical parts of this software is its maintenance,
                                                which requires the development of an accurate scheduled maintenance during the
                                                software development. It should state how consumers can request changes or
                                                submit reports. Certain key factors will be the focus of our administration efforts.
                                                    <ol>
                                                        <li> If any user has a defective product, our team will monitor it 24 hours a day, seven
                                                            days a week. And if they locate any, they will definitely fix the problem.
                                                            </li>
                                                        <li>They will continue to work on future updates and will inform and notify users about
                                                            them.
                                                            </li>
                                                        <li>They will improve the efficiency, reliability, and safety.
                                                            </li>
                                                        <li>The management team will also guarantee that the website's information and
                                                            services are up to date and accurate.
                                                            </li>
                                                    </ol>
                                            </li>
                                            <li>
                                                <b>Accuracy: </b> This Online Healthcare System will give all customers with verified and
                                                reliable information and prescriptions, and also keep track on a routine basis.
                                                
                                            </li>
                                            <li>
                                                <b>Usability:</b> The system will allow as many users as possible to access it. In
                                                furthermore, the system will have access to the account.
                                            </li>
                                         </ul>
                        </ul>
                    </p>
					</div><br><br>
                    <div id="item-A">
                     
					                        <h1>
                          Appendix
                        </h1>
                            
                    <div id="item-A-G">
                        <h2>

                            Glossary
                        </h2>
                        <p>
                            <b>SRS:</b> A software requirements specification (SRS) is a description of a software system to be developed. The software requirements specification lays out functional and non-functional requirements, and it may include a set of use cases that describe user interactions that the software must provide to the user for perfect interaction. <br><br>
                            <b>ICU:</b> An intensive care unit (ICU), also known as an intensive therapy unit or intensive treatment unit (ITU) or critical care unit (CCU), is a special department of a hospital or health care facility that provides intensive treatment medicine. <br> <br>
                            <b> NID:</b> The National Identity Card (NID) is a compulsory identity document issued to every Bangladeshi citizen upon turning 18 years of age. The NID is a government issued photo ID just like the Bangladeshi Driver’s licence, which is also a bio-metric, microchip embedded, smart identity card. The NID is required by Bangladeshi citizens for multiple essential public services, such as obtaining utility connections, as well as private services, such as opening bank accounts, in Bangladesh.
                        </p>
						
                </div><br><br>
                    
                




			</body>
            </html>
