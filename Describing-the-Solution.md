###Describing the problem
		a.       Regurgitating that we understood the project
                                                                           i.      Key areas, significant challenges
                                                                         ii.      Identify MVP and prioritize stories
	d.       Decomposing and prioritizing User stories to achieve MVP
		a.       How we broke it down
		b.       Could be OBE
	e.       Design principles and design decisions
		a.       Architecture
                                                                           i.      12 factor principles  - needs to apply to each area
                                                                         ii.      Our design approach to microservices architecture on OpenShift being employed on JETS uses functional decomposition, achieving single responsibility, loosely coupled, well published interfaces, and lightweight deployments via containers to enable independently deployable, maintainable, and upgradeable functionality as opposed to monolithic application development.
                                                                        iii.      Solution is scalable up and down – using predictive patterns, usage patterns, spikes in requests
					1.       Documented enpoints in README.md
                                                                        iv.      API management and API gateways (Kong) to orchestrate these services via technologies such as REST.
                                                                         v.      We provide continuous production support and maintenance activities as detailed in Section 1.1.6. Our monitoring and logging practices include multiple strategies to collect metrics and provide alerts and notifications proactively to stakeholders for faster resolution.
                                                                        vi.      Cloud enabled , zero downtime deployment, immutable architecture configurable Docker containers are used to readily deploy applications to a cloud and minimize differences between environments.
                                                                      vii.      Dependent components for microservice applications depoloyed as part of those micros as opposed to shared resources in infrastructure – explain why – gives us flexibility to replace microservices an autonomous container separated from infrastructure, self contained
                                                                     viii.      <<implementation architecture diagram>>
		b.       Security
                                                                           i.      Infrastructure level, application level, code level -  we will talk about how we handle security
                                                                         ii.      Public private subnets, vpcs separate, availability zones
                                                                        iii.      proactively incorporate security scans early in the pipeline and remediate any vulnerabilities as per Agency security policies to ensure protection against threats. On JETS we implement SonarQube, Twistlock, and HP Fortify for code security scanning. We implement event logging and notifications allowing for quick identification and response to unforeseen events.
		c.       Infrastructure
                                                                           i.      Referencing overall diagram
                                                                         ii.      Prod deployment environment – built this, can build in all tiers, IAC
                                                                        iii.      Pipeline environment -separate
                                                                        iv.      For JETS we embrace Infrastructure as Code (IAC) practices to define and create infrastructure using a high-level configuration
                                                                         v.      Terraform syntax creating a shared reusable blueprint of the environment across development, testing, staging and production. JETS also leverages OpenShift.
	f.        User experience (Jennifer)
		a.       Approach (Decomposing user stories, User centric, BDD, differentiated testing)
                                                                           i.      Our strategy for continuous improvement and collaboration includes Lean UI/UX design principles to develop and validate UI mockups via wireframes, rapid prototyping, and usability testing.
					1.       <<Jennifer to clarify what needs to be written>>
                                                                         ii.      Biggie for USCIS – 508 Testing using all DHS approved accessibility tools such as FireEyes Web Accessibility Toolbar (WAT) and Java Ferret.
					1.       Design with 508 in mind as part of the design principles
                                                                        iii.      United States Digital Services Compliant
		b.       Tools
                                                                           i.      Proposed tools: Balsamiq, Axure
                                                                         ii.      Used tools today: HTML5, CSS3, Javascript mockups
		c.       Examples – Show a part of the application
		d.       Benefits
	g.       Development (Lucas or Josh)
		a.       Approach
		b.       Quality
                                                                           i.      Peer and code reviews continually improve compliance to standards and best practices and ensure code meets the acceptance criterion defined to address functional, non-functional, and database development requirements. We fully test defect corrections and we only deploy
                                                                         ii.      Style plugins for eclipse?
                                                                        iii.      Bugs and issues are identified during these processes and documented as GitHub issues and worked through the workflow …
		c.       Security
                                                                           i.      <<get from Lucas or Josh>> - code level secure coding
                                                                         ii.      Need to talk about application level security – user auth, etc.
		d.       Tools (Sonarqube, eclipse…)
                                                                           i.      Eclipse
                                                                         ii.      Atom (Sublime, VS Code)
                                                                        iii.      Frameworks – Spring Boot, etc.
					1.       Angular2, SenchaJS
                                                                        iv.      Maven
		e.       Unit testing (Automation..)
                                                                           i.      Automation of test cases for unit, integration, regression, security and load ensures that our code is of high quality and ensures Availability, Maintainability, Vulnerability, and Reliability.
		f.        Logging
                                                                           i.      <<tbd>>
		g.       Examples
		h.       Benefits
	h.       Automated testing (Josh)
		a.       Approach (Test coverage)
                                                                           i.      80% test coverage
                                                                         ii.      Automated testing is triggered on committed code for functional, security, load, stress, and 508- compliance.
                                                                        iii.      Taken care of by the pipeline, builds fail if fails on testing
                                                                        iv.      This is continuous
                                                                         v.      Selenium will be used for continuous testing but..
                                                                        vi.       
		b.       Tools
                                                                           i.      jUnit
                                                                         ii.      Integration tests
                                                                        iii.      Triggered by Maven
                                                                        iv.      No mock frameworks because we are testing at the unit
                                                                         v.      Embedded mongo to do integration testing
                                                                        vi.       
		c.       Examples
		d.       Benefits
	i.         CI/CD Pipeline (Kevin)
		a.       Approach
                                                                           i.      Smooth, one touch, automated mechanisms to build code from source, test
					1.       Push button setup
						a.       Need to take credit for all these tasks
						b.       Inclusive of github tasks
                                                                         ii.      Maintainable, separate repostiories, configuration management, how is the software updated (Jenkins, etc.)
                                                                        iii.      Built with a builder, who handles everything else …
                                                                        iv.      Jenkins
                                                                         v.      Not AWS specific tools are used to enable portability to other cloud providers.
		b.       Infrastructure as code (Maintainability, robustness…)
		c.       Security of the pipeline (network, etc. – builder only runs once, lowest level of privileges for accounts)
		d.       Tools
                                                                           i.      <<Insert Pipeline Graphic>
                                                                         ii.      Github, Jenkins, SonarQube, Nexus, Openshift, Slack
		e.       Benefits
	j.         Deployment  (Kevin)
		a.       Automation in deployment
		b.       Deploy in cloud
		c.       Manage
		d.       Monitor
                                                                           i.      We also leverage health check probes in OpenShift,
		e.       Slack channel
	k.       Solution demonstration (Jennifer)
	l.          
