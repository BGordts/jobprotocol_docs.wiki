:warning: It's early days for our API, so things might change quickly. Suggestions and feedback always welcome at team at jobprotocol.xyz!

# Basics
Job Protocol is an open recruitment marketplace. Companies can list open roles and attach a bounty or placement fee. Anyone can refer candidates for these open roles, and if the company ends up hiring a candidate, the referrer earns the bounty.

We use the following terminology in our documentation:
- **Company**: The entity posting roles. Currently, we only accept Web3 projects / companies / DAOs...
- **Role**: A full time open position at a Company.
- **Bounty**: The placement fee or reward attached to a Role given to the Referrer that refers the Candidate that ends up being hired by the Company for the Role.
- **Candidate**: A candidate to fill an open Role.
- **Referrer**: Someone referring a Candidate to an open Role.

You can find an overview of all open roles on our website: https://app.jobprotocol.xyz/.

# Set up
To get access to the Job Protocol API, please follow these steps:
1. Create an account on `https://app.jobprotocol.xyz/` by clicking `Become a Referrer`.
2. On the top right, go to `Settings`.
3. Click on `Generate new API key`.
4. Copy the API key that is displayed, you'll need it to authenticate all your API requests.

# Authentication
To authenticate your API requests, you need to set `X-API-KEY` HTTP header to your API key (see setup above).

# Endpoints
## `/roles`
Fetch all live roles. Includes personal referral link per role.

:warning: Can take a while to load, especially on your first call, as personal referral links are created for each role. Should go faster from there.

Endpoint: `https://backend.jobprotocol.xyz/roles`. Method: `GET`. Parameters: none.

Result object
- `success` - `true` | `false` - Did the request complete successfully?
- `message` - `string` - (Only when `success == false`) error message detailing the error that occured.
- `roles` - `array<object>` - (Only when `success == true`) list of live roles
    - `role` - `object` - Role information
        - `title` - `string` - Title of the role
        - `job_description` - `string` - The job description in rich text formatted with BBCode (https://en.wikipedia.org/wiki/BBCode)
        - `location` - `string` - The location(s) where the company is hiring. Can be timezones.
        - `bounty` - `number` - The Bounty for this role. This is how much the referrer of the candidate that ends up being hired earns.
        - `salary_min` - `number` - If == 0: no salary information is provided. If != 0: the low end of the salary range.
        - `salary_max` - `number`  If == 0: no salary information is provided. If != 0: the high end of the salary range.
        - `equity_pct_min` - `number`  If == 0: no equity grant information is provided. If != 0: the low end of the equity grant range (part of compensation).
        - `equity_pct_max` - `number`  If == 0: no equity grant information is provided. If != 0: the high end of the equity grant range (part of compensation).
        - `role_id` - `string` - The ID of the role.
        - `state` - `string` - Currently, always `Live`, meaning that the role is open and accepting new candidates. Hidden / closed roles are currently not returned.
        - `company` - `object` - Information of the company listing this role
            - `name` - `string` - Name of the company
            - `logo` - `string` - URL hosting the logo of the company
    - `referral_link` - `string` - Personal referral link. Every candidate that applies to the role through this link will be attributed to you.
    - `referral_id` - `string` - Referral id.


Example result:
```
{
    "success": true,
    "roles": [
        {
            "role": {
                "title": "Testing Architecture Specialist",
                "job_description": "[h3][b]Position Overview[/b][/h3]\nConceived on the back of the 2017 crypto wave, Pocket Network was borne of a realization. While Infura enabled the ICO boom, it also made it extremely vulnerable due to operating as a single point of failure. A secure, efficient, and censorship-resistant future for Web3 must be enabled by truly decentralized infrastructure, not by centralized platforms gating access to networks.\n\nThe pitfalls of Web2 become more obvious by the day - security breaches, gatekeepers, and ever-more aggressive censorship have turned the open-source dream of the free internet into increasingly dystopian surveillance and control system. Pocket Network offers a radical escape: a means to bring the free internet back, only this time it's unstoppable.\n\nOur engineering department currently includes a small stable team – specialists in critical areas, our CTO, and our CEO. We’ve achieved a great deal, but we also understand that “what got you here, won’t get you there”. We will be scaling up the engineering team in 2022 and we want to bring smart people aboard that will help make fulfill the goals and deliver the best platform while ensuring quality.\nThat’s where you come in: you will be in charge of everyday research, design, and development of new testing frameworks for the Pocket Blockchain Protocol to ensure quality and provide QA Guidelines across the team and the project. You will have to drive your progress and propose new ideas and solutions that will make our Protocol be faster, leaner, robust, and secure.\n\nYou will need to architect, design, and implement the tooling that will ensure the quality of the Pocket Network client, in an efficient, automated, and replicable way. You will also be an active participant in the protocol research and development effort, making sure that any feature or attribute of the system quality can be properly measured, assessed, and improved on.\n\nYou should also be an active member of the Pocket community, you will have to be a leader and role model for community developers that will join the project. You will have the opportunity to do research and present papers that will drive and motivate others to participate in the development of the Blockchain Protocol.\n\nSuccess will be measured primarily in qualitative terms, which may include but are not limited to: participating in ideation meetings, bringing new ideas to the table and running research to find the best solutions, and implementing those ideas with quality in mind.\n\n[h3][b]Key Projects & Objectives[/b][/h3]\n[ml][ul][li indent=0 align=left]R&D[/li][ul data=1][li indent=1 align=left]On a daily basis, you will be running research, designing systems, and participating in ideation meetings to bring new solutions to the table[/li][li indent=1 align=left]Participate in other member’s Ideas, by discussing and proposing improvements[/li][li indent=1 align=left]Help another team member to run research and comparison about different options[/li][li indent=1 align=left]Write reports and papers about research results[/li][li indent=1 align=left]Accept suggestions, ideas and help with your research tasks[/li][li indent=1 align=left]Propose testing solutions and testing plans for every new aspect of the project[/li][li indent=1 align=left]Ensure that other team members provide options to ensure project quality from the ground up[/li][/ul][li indent=0 align=left]Implementation[/li][ul data=1][li indent=1 align=left]Create testing infrastructure to support development[/li][li indent=1 align=left]Describe testing strategies for every project goal[/li][li indent=1 align=left]Implement QA systems for every step of the development and deployment process using automated tools and automated pipelines[/li][li indent=1 align=left]Work side by side with the infrastructure specialist to implement automated testing tools down the pipeline[/li][li indent=1 align=left]Work side by side with Protocol Specialist to ideate features with testing and QA mindset first, ensure that everything is testable and accountable[/li][/ul][li indent=0 align=left]Review[/li][ul data=1][li indent=1 align=left]Code review implementations, comment and suggest improvements[/li][li indent=1 align=left]Help other team members to unblock their work[/li][li indent=1 align=left]Participate in projects by providing your best knowledge[/li][li indent=1 align=left]Review community contributions and help the community participation on the project[/li][/ul][li indent=0 align=left]Role model[/li][ul data=1][li indent=1 align=left]Participate in community channels, answer questions, and review projects[/li][li indent=1 align=left]Follow the contribution guide patterns to be an example for the community[/li][li indent=1 align=left]Identify improvements and bugs on community forums and GitHub comments[/li][/ul][/ul][/ml]\n[h3][b]﻿Who We’re Looking For and Why You Should Care[/b][/h3]\nAs a mission-driven organization, Pocket Network is a rewarding and engaging place to work for those who embrace our core ethos, which could be distilled as a commitment to results, truth, openness, kindness, stewardship, gratitude, and collaboration. Huge egos need not apply. At Pocket, the best idea wins.\n\nYou’ll come from a production environment in software engineering. You have a DevOps background and probably experience in automated tooling. What’s most important is that you’re a relentless optimizer and tinkerer, a great systems thinker who can see how pieces of a process fit together, then deconstruct, rebuild and optimize them in order to produce improved outcomes (and test, test, test). You’ll be a skilled practical problem solver who enjoys finding weak links and experimenting with ways to improve them.\n\nYou have some understanding of Computer Science, Networking, P2P, and preferably GoLang. You’ve been working on related areas like Infrastructure, Cloud, Backend, and CI/CD tooling. You love thinking about QA first, designing fault-tolerant systems and necessary automated testing tools that ensure project quality on every step. You think on QA first, analyzing every new proposal how can be tested and how we can ensure quality.\n\nAs such, while it’s important you have a grounding in a real-world software engineering environment, it’s mindset and attitude we’re looking for more so than any specific tech stack, job title, or level of experience. If you love engineering but wish you could spend less time on the minutiae and more time on building and optimizing a well-oiled software production machine, this might just be exactly the job for you.\n\nPocket is an idea whose time has come. While the fundamental engineering, product, and revenue infrastructure are in place and product-market fit has been proven, the vast majority of potential and impact lies in the future. For ambitious builders and innovators, there couldn't be a better time to join us. And you’ll get to help us solve one of the most urgent and pressing problems of our time – a generational crisis - by helping us to build secure, censorship-resistant Web3 infrastructure and restore the free and open internet.\n\n[h3][b][color=rgb(59, 59, 59)]Requirements[/color][/b][/h3]\n[color=rgb(59, 59, 59)](Please read the above)[/color]\n[ml][ul][li indent=0 align=left]Excellent English communication skills, both written and verbal[/li][li indent=0 align=left]Deep understanding of Computer Science and Networking. You don't just use tools and frameworks, you also understand how they work under the hood.[/li][li indent=0 align=left]+1y experience in DevOps[/li][li indent=0 align=left]You’ve experience working on projects that are related to Infrastructure, Cloud, Backend, and CI/CD tooling[/li][li indent=0 align=left]Experience with QA[/li][li indent=0 align=left]Have worked on a significant system from scratch[/li][li indent=0 align=left]Some professional experience in blockchain[/li][/ul][/ml]\n[h3][b][color=rgb(59, 59, 59)]Nice to haves[/color][/b][/h3]\n[ml][ul][li indent=0 align=left]You have a computer science degree.[/li][li indent=0 align=left]Experience with GoLang[/li][/ul][/ml]\n",
                "location": "Tampa - Santo Domingo - Remote (EST +/- 6)",
                "bounty": 14000,
                "company": {
                    "name": "Pocket Protocol",
                    "logo": "https://s3.amazonaws.com/appforest_uf/f1650444127733x183565771670283650/pocketnetwork.png"
                },
                "salary_min": 100000,
                "salary_max": 150000,
                "equity_pct_min": 0.1,
                "equity_pct_max": 0.5,
                "role_id": "1648243697965x571473812358168600",
                "state": "Live"
            },
            "referral_link": "https://app.jobprotocol.xyz/p/8ifj",
            "referral_id": "8ifj"
        },
        {
            "role": {
                "title": "Protocol Engineer",
                "job_description": "Do you want to help build the foundations of a better web alongside a passionate, high-impact team? [color=rgb(115, 117, 120)][url=http://3boxlabs.com/]3Box Labs[/url][/color] is building the data rails for Web3, [color=rgb(115, 117, 120)][url=http://ceramic.network/]Ceramic Network[/url][/color]. Already used by 1500 of the world's most ambitious applications, Ceramic is the building block for composable data.\n\nYou'll tackle novel challenges, work closely with incredible partners and our rapidly growing community, and help us reinvent how data is managed online.\n\n[h1][b]The Role[/b][/h1]\nAs a Protocol Engineer, you will join the Ceramic Core Protocol Team in working on problems related to distributed consensus, sharding, peer-to-peer networking, cryptography, object capability systems, blockchain system design, and more. \n[h3][/h3]\n[h3][b]Key outcomes in your first year[/b][/h3]\n[ml][ul][ul data=1][li indent=1 align=left]You have added several key capabilities to the Ceramic Protocol, built with consideration for maintaining strong consensus properties, scalability, and test coverage to ensure a high quality implementation.[/li][li indent=1 align=left]You have contributed heavily to one or more of the following key focus areas, building both features and expertise in the domain: horizontally scaling the peer-to-peer pubsub network while maintaining strong peer connectivity; adding more sophisticated consensus models such as multi-writer data structures built on CRDTs; adding cryptographically enforced data confidentiality and an Object Capability-based access control system; building out our test infrastructure to enable complex multi-node testing scenarios; preliminary design of the Ceramic blockchain and cryptoeconomics[/li][li indent=1 align=left]You have helped mature the Ceramic testing infrastructure to enable us to ship new versions and features quickly while maintaining a high bar of quality[/li][li indent=1 align=left]You have contributed to protocol scalability, collaborating with the rest of the team on a plan for future network growth with proper tradeoffs around sharding, consensus, and peer-to-peer network connectivity[/li][li indent=1 align=left]You have helped improve the experience for developers building on Ceramic. Every feature or API you work on is clear, well-documented, and free of any major surprises. Overall developers find Ceramic easy to use, understand, and reason about[/li][li indent=1 align=left]You have coordinated with the maintainers of the rest of the Ceramic stack and open identity systems such as IDX and 3id-connect to ensure that they are successful and that the core protocol development remains responsive to their needs. Because of this effective coordination, the powerful user-centric identity model of tools built on Ceramic continue to drive growth and adoption of the core Ceramic protocol[/li][li indent=1 align=left]You have worked with the community to increase understanding and adoption of Ceramic by doing such things as improving documentation, answering community questions, speaking publicly about Ceramic, etc.[/li][/ul][/ul][/ml][h3][/h3]\n[h3][b]You're likely a great candidate if you have...[/b][/h3]\n[ml][ul][ul data=1][li indent=1 align=left]Experience with distributed systems, especially with distributed consensus, horizontal scaling, databases, peer-to-peer systems, blockchains, etc.[/li][li indent=1 align=left]Experience with multi-threaded/highly concurrent software[/li][li indent=1 align=left]Built and supported infrastructure software used by other developers to run their production applications[/li][li indent=1 align=left]A commitment to testing and an understanding of the importance of robust testing frameworks[/li][li indent=1 align=left]An ability to understand and communicate effectively about tradeoffs in various designs and software architectures[/li][li indent=1 align=left]Strong communication and collaboration skills, and a desire to work as part of a team committed to a common goal[/li][/ul][/ul][/ml]\n[h1][b]The Team[/b][/h1]\nWe are a lean, voraciously curious team from across the globe. We have 5 years of expert remote work experience and frequent (and awesome) team retreats to spend time together. We are impact-driven, intentional about our role, communications, and actions, and intensely focused on building quality tools for our open source community. We believe a better model for managing data online can give power back to users and builders, that this model is key to a growing movement, and that our team is a critical part of making that movement successful.\n\nWe pay competitively and fairly across the globe, offer great and flexible benefits, and view everyone on our team as an owner -- both with generous equity grants and lots of agency to help set our direction. We're backed by an incredible community and the best investors in the space (USV, Placeholder, Variant, Multicoin) who have [color=rgb(115, 117, 120)][url=https://www.notion.so/threebox/Investment-Theses-3Box-Labs-Ceramic-9b7fe3e926e44f55a22559658377b6d1]deep conviction[/url][/color] in our mission.\n\nWe are committed to [color=rgb(115, 117, 120)][url=https://www.notion.so/threebox/About-3Box-Labs-7100eadf86624b1ba00793da29a08711#fd55a523870040cb91b83e22dd73c49f]building a diverse and inclusive team[/url][/color]. We cannot succeed in our mission without it. People that identify with groups traditionally underrepresented in tech are particularly encouraged to apply. \n\n[color=rgb(115, 117, 120)][url=https://www.notion.so/threebox/About-3Box-Labs-7100eadf86624b1ba00793da29a08711]Learn more about 3Box Labs here[/url][/color].",
                "location": "Remote (GMT-7 to GMT+3)",
                "bounty": 17000,
                "company": {
                    "name": "Ceramic",
                    "logo": "https://s3.amazonaws.com/appforest_uf/f1649751300562x968904865270045800/609b2ba76d637745d781160e_logo-ceramic-p-500.png"
                },
                "salary_min": 115000,
                "salary_max": 210000,
                "equity_pct_min": 0.1,
                "equity_pct_max": 0.45,
                "role_id": "1649751395965x874495530172940300",
                "state": "Live"
            },
            "referral_link": "https://app.jobprotocol.xyz/p/02ig",
            "referral_id": "02ig"
        },
        {
            "role": {
                "title": "Developer Ecosystem Lead",
                "job_description": "[url=https://pokt.network]Pocket Network[/url] is the leading decentralized blockchain infrastructure protocol, with support for dozens of the major Web3 networks and billions of weekly relays.\n\nWe are looking for someone who is a Web3 wizard and master communicator who can accelerate the growth of our community of DApp Developers and Node Runners.\n\nThe ideal candidate operates like many of our Web3 friends do; they’re deeply curious about all corners of Web3, passionate about the principles of open-source, and have an obsessive attention to detail.\n\nBecause Pocket Network is chain-agnostic node infrastructure in service of DApp developers, you’ll need to get comfortable with a breathtaking breadth of knowledge – how to build DApps and run nodes for every blockchain, via Pocket Network – and become an inspirational voice for the Web3 ecosystem.\n\nWhat you’ll be doing:\n[ml][ul][li indent=0 align=left][b]Developer Evangelism[/b] – Evangelize developers by creating content & SEO strategies that pull them in to Pocket’s orbit, spanning across all chains and app categories, and all formats such as blogs, webinars, podcasts, events, and sponsorships.[/li][li indent=0 align=left][b]Developer Community[/b] – Channel our community building strategies towards developers, including coordinating developer advocates within our community and supporting developers on their journey to becoming core contributors.[/li][li indent=0 align=left][b]Developer Experience[/b] – Help our Product and DevRel teams to optimize the entire developer journey, ensuring support/activation at every step. Do user studies with developers to understand their paint points and ensure DevRel is addressing them.[/li][/ul][/ml]\nExperience:\n[ml][ul][li indent=0 align=left]Experience doing developer advocacy/evangelism for a scale-up.[/li][li indent=0 align=left]Experience building open-source developer ecosystems.[/li][li indent=0 align=left]Excellent written communication skills, demonstrable by previous documentation/guides.[/li][li indent=0 align=left]Excellent orator willing to speak in front of an audience (virtual and/or IRL).[/li][li indent=0 align=left]Keen organizational abilities with a focus on what’s best for the users.[/li][li indent=0 align=left]High-performance self-starting operator comfortable in remote-first environments.[/li][li indent=0 align=left]Can design processes to make distributed working scalable and efficient.[/li][/ul][/ml]\nBonus Points:\n[ml][ul][li indent=0 align=left]Experience with building applications that interface with an EVM blockchain (web3.js, ethers, web3.py etc).[/li][li indent=0 align=left]Experience/curiosity running full nodes.[/li][li indent=0 align=left]Experience managing communities.[/li][li indent=0 align=left]Experience contributing to DAOs.[/li][li indent=0 align=left]Strong Meme game.[/li][/ul][/ml]\nCharacteristics:\n[ml][ul][li indent=0 align=left]Veracious curiosity for all things Web3 development.[/li][li indent=0 align=left]Can toggle between leader, teammate, steward, community member.[/li][li indent=0 align=left]Can toggle between “professional” and “casual” voices.[/li][li indent=0 align=left]Would be doing this anyway in Web3 communities or, even better, already is.[/li][/ul][/ml]\nWhat we are offering:\n[ml][ul][li indent=0 align=left]$120-150k USD Salary + POKT incentive package, depending on experience.[/li][li indent=0 align=left]Healthcare/Benefits, all that jazz.[/li][li indent=0 align=left]Flexible work schedule.[/li][li indent=0 align=left]Opportunities to travel the world and explore digital nomad lifestyles.[/li][li indent=0 align=left]Training, mentorship, and coaching from anyone in our network.[/li][li indent=0 align=left]A team that feels like a family.[/li][li indent=0 align=left]Many challenges to keep you engaged.[/li][/ul][/ml]",
                "location": "Tampa - Remote (EST +/- 6)",
                "bounty": 4000,
                "company": {
                    "name": "Pocket Network",
                    "logo": "https://s3.amazonaws.com/appforest_uf/f1648242977026x532388692260593400/pocketnetwork.png"
                },
                "salary_min": 120000,
                "salary_max": 150000,
                "equity_pct_min": 0.1,
                "equity_pct_max": 0.5,
                "role_id": "1650534923236x291181030829719550",
                "state": "Live"
            },
            "referral_link": "https://app.jobprotocol.xyz/p/9hji",
            "referral_id": "9hji"
        }
    ]
}
```