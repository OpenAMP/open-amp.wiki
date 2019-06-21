= Meeting Notes =

== WW02 ==
=== Agenda ===
* [https://github.com/OpenAMP/openamp.github.io/blob/master/fomalizing/Formalizing%20OpenAMP%20project.pdf Formalizing OpenAMP project] – recently we have been working on investigating different approaches on how to set up an open-source project. In this presentation, we would like to present a few approaches, pros and cons - Felix, Stefano


=== Meeting Notes ===
Members will go over the presentation another time and will brainstorm offline. We will have a follow up meeting and will try to make a decision jointly

== WW10 ==
=== Agenda ===
* Come up with agenda for Linaro Connect
* Welcome session during Linaro Connect to demo OpenAMP
* Webex session to demo OpenAMP (a few weeks later)
* Lazy evaluation of new time (as more and more companies are interested in joining OpenAMP meeting)


=== Meeting Notes ===
Attendees: Bill, Loic, Arnaud, Felix, Stefano, Wendy and Ed.
* Agenda for Linaro Connect:
** Formation of the OpenAMP
** Buffer sharing and/or big data
*** dma_buf import (in Linux kernel)
*** shared mem api update
** CI loop
** System device tree update
** Organizing meeting
* Welcome session during Linaro Connect to demo OpenAMP – Ed Mooring (from Xilinx) works on presentation. Ed has already got a Linaro template presentation and works on it.
* Lazy evaluation of new time – no objections if it would be applicable.

== WW18 ==
=== Agenda ===
OpenAMP Relaunch
* Intro to OpenAMP
* Intro to new organization
* Call to action
=== Meeting Notes ===
Attendees: Jean Labrosse (Silicon Labs, Micrium), Bill Mills (Linux strategy at TI), Clement Leger (Kalaray), Danut Milea (Windriver), Maarten Koning (Windriver), Etsam Anjum (Mentor Graphics, Co-authored 1st version OpenAMP with Wendy), Loic Pallardy (ST Micro), Arnaud Pouliquen (ENEA), Patrik Stromblad (Green Hills), Tim Reed (Green Hills), Tomas Evensen (Xilinx), Felix Rubinstein (Manager of OpenAMP team at Xilinx), Ed Mooring (OpenAMP maintainer at Xilinx), Stefano Stabellini (Xilinx), Bruce Ashfield (Xilinx), Nathalie Chan King Choy (Helping Xilinx on various open source efforts)
* OpenAMP has been around 4 years
* Looking for founding members
* Vision statement
** Something like what's in this slide, which Tomas came up with. New OpenAMP steering committee can refine it.
** Open Source is the fastest way to standardize something these days
** Business-friendly license
*** Even proprietary implementation is OK (e.g. safety certified)
** Reference platform
* Heterogeneous Embedded System
** Need to communicate & configure across ELs, Security env, OEs
** How to integrate Linux, baremetal, commercial RTOS?
* Simplifying SW for Heterogeneous env
* No questions from group
* OpenAMP initiative
** Non GPL cleanroom implementation: BSD license
** MCA not very active these days, so want to start an independent org
* Lifecycle Management
* Messaging: Master/Remote IPC with RPMsg
** A lot of people have their own client rpmsg code
** Transport over shared memory
* Messaging: VirtIO
** Hypervisors used it for sharing networking, filesystems, etc.
* Low level abstraction: Libmetal
** Why libmetal?
*** In Linux user space it provides API that looks like a baremetal API
** Gives you access to low-level primitives
** Lets you have RPMsg running in user space, using VirtIO -> Gives you VirtIO from userspace
** Risk of abstraction layers: Overhead.  Working on it the past year
* Proxy operations: Share resources
** e.g. printf to serial port or read/write file on the Linux partition
** Proxy process handles requests from RTOS
** Baremetal on another core can be managed like a process in Linux
** Want to do more of as we go forward
* Resource configuration
** e.g. MPSoC: How to configure all this?
** Has been done pretty ad hoc
** Want to standardize
* Looking into device trees as one way to standardize
** OpenAMP is a group that's interested in embedded systems, so is the right group of people to have these discussions, along with devicetree.org
** Can use for verification: Make sure that 2 things aren't using the same device or memory area
** Tools to "prune" system device tree into a regular device tree
** For internal baremetal & FreeRTOS, drive
*** Do it on host
*** Populate .h & .c files from DT
** Want to encourage ppl to adopt a common format to get this info -> interop would be a benefit
* No questions from group
* Creating new OpenAMP project org
** Need governance & formalization
*** Mailing list
*** What are rules to become maintainer?
*** How to check in?
*** How often to release?
** Linaro Community Project
*** Important: Will be independent group.  Just using Linaro's mechanism & infrastructure to get going.
** Finance: Linaro will manage the bank account
** Vision: Want it to be a low fee organization - just enough to keep the lights on
*** This makes it a no-brainer & reduces barrier to joining
*** Goal: 10 founding members
** Future: Can consider improving website, add a CI lab, hire a project manager
*** Then could discuss if need to increase fee a little
* Next steps
** Project structure
*** Linaro has templates for how you can organize your project
*** We will start very simple
** Discuss fees & budget
*** $2500 is just a suggestion right now
** In the past, had f2f meetings at Linaro Connect
** Legal: Should be pretty low-touch b/c not very complicated docs
** Proposing to change weekly OpenAMP meeting to bi-weekly
*** Can have specialized topic meetings aside
*** Would talk about project structure here
* Bill: Looks good. Let's do it.
* Clement: Regarding funding
** What do you expect founding members to bring to the group?
** Tomas: Keeping it low key.
*** Vision: People will find value great enough that will contribute to the OpenSource project
*** To-date: 
**** Nordic, ST, Linaro, Mentor, Xilinx contributed
**** Additional other companies have been using it
*** Yearly member fee
*** Come to the regular meetings as much as you can (1hr, probably bi-weekly)
** Contribute to Linux kernel? OpenAMP?
** Tomas: 
*** Could be to Linux kernel, System DTs, port your OS to OpenAMP & upstream when possible
*** Bjorn Anderson is part of the group 
*** Want to make sure new features are compatible with Linux kernel
*** Collaboration on discussions (e.g. adding zero copy)
* Loic
** When have list of features to develop kernel side, propose to review with Linaro
** Need more review of patches. Was hard without mailing list
* Tomas
** Would like discussion of industry-wide issues
*** e.g. Wouldn't it be great to standardize configuration?
** Would like to have different companies describe their use cases b/c can be big eye-opener/learning experience 
* Loic
** ST: OpenAMP is not 1 unique product. You must customize to your architecture.  We have different needs, different SoC architecture.
** Would like to see goal to make OpenAMP scalable, so you can choose to take 1 feature or full set of features
* Tomas:
** Would like to minimize differences between vendor systems
** Make it easier for RTOS vendors to deal with all the SoCs out there -> Add to future slides
* Call to action
** Anyone on the fence or have questions - feel free to reach out to Tomas
** Share with anyone in your company, or outside your company - we want to be as inclusive as possible
* Tomas will send out the paperwork & initial template from Linaro in about a week
* Maarten: Can you share the slides?
** Tomas will send

== WW20 ==
Attended: Tomas E., Tony McD., Mark G., Arnaud P., Bruce A., Clement L., Dan M., Etsam A., Felix R., Loic P., Maarten K., Nathalie CKC
 
=== Agenda ===
* Nail down the details for the new OpenAMP organization. I have sent the templates to the people who have expressed interest in being a founding member.
* Linaro LITE coding days - any OpenAMP activities? (Not covered)
* Topics for future meetings

=== Meeting notes ===
* Bill can’t make it today but is working on logo
* Have openampproject.org & .com, No longer have openamp.org & .com
** AMP -> Audio equipment
** AMP -> Google Accelerated Mobile pages
* Reviewed & discussed Linaro project templates for Membership Agreement and Charter.  Nothing really to change for the Anti-trust agreement.
* Next call will be next week, due to holiday in France in 2 weeks

== WW21 ==
=== Agenda ===
* Finalize open items in the membership agreement
* System Device Tree update – if time (Not covered)

=== Meeting notes ===
* How to get good publicity and attention for the OpenAMP Project re-launch?
** Best timing would be to align with a big event like Linaro Connect or ELC because the press will be paying attention then.  Have signatures/endorsement by all the Platinum Members.
* Discussed open items in Membership Agreement and Charter
** Removed General membership
** Deferred a number of decisions to the Governing Board.  Idea: Keep things as simple as possible for launch.
* Bill showed us his ideas for possible logos
* Action items
** Bill: Concern about Charter requirement for all new inbound code contributions having to be BSD-3.  Bringing in other modules (e.g. on host) may be of other permissive license types.  Bill has action item to look at what Yocto charter has done.
** Bill: Send out logo drafts for everyone to review & think about.
** Nathalie: Clean up Membership Agreement and Charter doc and send out clean version
** All: Have their Legal teams review Membership Agreement and Charter doc + Anti-trust doc
** Tomas: Ask Linaro to review changes we made to their Membership Agreement and Charter template.  Also ask them about how they get their project logos designed.
* Next meeting: June 6th

== WW25 ==
Attended: Arnaud P., Azzedine T., Bill F. (Linaro), Bill M. (TI), Bjorn, Bruce A., chenroid, Clement L. (Kalray), Dan M. (Wind River), Don H., Ed M., Eric F. (TI), Etsam A. (MGC), felix, Joakim B. (Linaro), Kumar G., Loic P. (ST), Maarten K., Mark G. (TI), Nathalie CKC, Rob H., Saravana K. (Google), Stefano S., Suman A. (TI), Tomas E., Tony McD. (Xilinx), Trilok S. 

=== Agenda ===
* Tomas: System Device Tree presentation
* Bruce: Lopper demo
* Kalray: Suggestions for OpenAMP Project membership agreement additions, if time.  (Ran out of time, didn't cover)

=== Meeting notes ===
* Tomas' presentation about System Device Trees, may be familiar to some.  Sets the context for Bruce's Lopper demo.
** Tomas sent out the slides to everyone. You can find them [here](https://drive.google.com/open?id=1M7S3-OqMJzDxUHIQFzRQPF6lALNYX-Uy).
* OpenAMP Project re-launch is planned as a Linaro Community Project & will include AMP aspects of System Device Trees.  Contact Tomas if you're interested in being a founding member - 8 so far.  $2500/yr membership to "keep the lights on" (e.g. mailing list, webpage, etc.).
* Lopper: 
** Term from gardening - cutting tool for pruning trees.
** The inputs are known files.  The tools are open source.
* Questions after demo: 
** Saravana K. (Google): You're not actually transforming the address? e.g. 0 vs. all Fs
*** Bruce: Correct, not currently.  Next, will implement ranges.
*** Stefano: Should be able to handle your case using ranges.
** Rob H.: Presentation says the tool is open source, but is the code available?
*** Bruce: Not ready yet.  Planned.  Still in early prototype phase.
*** Tomas: Need to add documentation.  Bruce is full time on this and Stefano is working on spec.
** Bjorn: Couldn't you implement this with platform dtsi and domain-specific and board dts?  Why use superset dts?
*** Stefano: 
**** Still need ranges property under CPU cluster & need to be able to prune
**** See value in describing full platform.  Some customer personas do want this info.
**** Demo is showing just 1 file, for simplicity.  Can still use include files.
*** Kumar: With a full platform described, can do error checking/validation, and other tools can have access (e.g. Xen at runtime), can see what resources are secure vs. not
*** Tomas: In future (not implemented yet) could have wildcards.  Could build whitelists of what can be included.
* Action items
** Tomas, Bruce, Stefano: Give a progress update to the larger audience in a couple months
** Azzedine: Host a deep dive technical discussion at Linaro Connect in September (perhaps day before or after)
*** Tomas agrees we should do this & maybe even have some coding
** Nathalie: Poll to see who will be at Linaro Connect, ELC, ELC Europe, Linux Plumbers
*** Goal is to make sure to have discussion opportunities available to those who are not Linaro members
