# Secure Packages with CodeArtifact

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codeartifact-updated)

**Author:** Łukasz Brodziak  
**Email:** lukasz.brodziak@gmail.com

---

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Introducing Today's Project!

In this project, I will demonstrate how to create CodeArtifact repository for my CI/CD pipeline. I'm doing this project to learn basic concepts of CodeArtifact.

### Key tools and concepts

Services I used CodeArtifact. Key concepts I learnt include creting CodeArtifact repository, using it to store Maven packages needed to build my project. Also I learnt how to create and publish my own packages.

### Project reflection

This project took me approximately... The most challenging part was... It was most rewarding to...

This project is part three of a series of DevOps projects where I'm building a CI/CD pipeline! I'll be working on the next project...

---

## CodeArtifact Repository

CodeArtifact is a secure, central place to store all your software packages. An artifact repository gives a consistent, reliable place to store and retrieve these components. 

A CodeArtifact domain is like a folder that holds multiple repositories belonging to the same project or organization. Domains give you a single place to manage permissions and security settings that apply to all repositori

Upstream repositories are like backup libraries that the primary repository can access when it doesn't have what you need. 

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_n4o5p6q7)

---

## CodeArtifact Security

### Issue

To access CodeArtifact, we need an authorisation token. I ran into an error when retrieving a token because by default, the EC2 instance doesn't have permission to access other AWS services (including CodeArtifact). This is intentional - AWS follows the "principle of least privilege," meaning resources only get the minimum permissions they need to function.

### Resolution

To resolve the error with my security token, I created an IAM role with attached policy. This resolved the error because the policy attached to the role allows the role to get the security token.

It's security best practice to use IAM roles because it allows for granular control of oermissions by attaching one or more security policies following the rule of least privilege.

---

## The JSON policy attached to my role

The JSON policy I set up grants permission to get authentication tokens, find repository locations, and read packages from repositories and allows temporarily elevated access specifically for CodeArtifact operations.
This follows the "principle of least privilege" - granting only the minimum permissions needed to perform the required tasks, enhancing security posture.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_23rp7q8r9)

---

## Maven and CodeArtifact

### To test the connection between Maven and CodeArtifact, I compiled my web app using settings.xml

By configuring settings.xml properly, we're creating a seamless connection between Maven and CodeArtifact. Builds will automatically authenticate and pull dependencies from the right place without having to think about it again. It's one of those "set it up once, benefit forever" kinds of configurations that make a developer's life much easier.

Compiling means turning application code into executable files.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_c17eace8)

---

## Verify Connection

After compiling, I checked the CodeArtifact repository. I noticed that it contains a list of Maven packges used to compile the project.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Uploading My Own Packages

In a project extension, I also decided to create my own custom package. This is useful in situations where we create proprietary, custom, in-house code to be shared internally but keep private from the outside world. Companies use this to distribute everything from shared UI components to specialized data processing libraries without exposing their intellectual property.

To create my own package, I created a file containing my code and then created a tar.gz archive. I also generated a security hash that will be verified after someone downloads my code.

To publish the package, I used a cloud console command: 
aws codeartifact publish-package-version \
  --domain nextwork \
  --repository nextwork-devops-cicd \
  --format generic \
  --namespace secret-mission \
  --package secret-mission \
  --package-version 1.0.0 \
  --asset-content secret-mission.tar.gz \
  --asset-name secret-mission.tar.gz \
  --asset-sha256 $ASSET_SHA256
When I look at the package details in CodeArtifact, I can see
informaton about package like version, name, package status etc.

To validate my packages, I downloaded and unpacked the tar archive and opened the file.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_sm12-upload)

---

# Secure Packages with CodeArtifact

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codeartifact-updated)

**Author:** Łukasz Brodziak  
**Email:** lukasz.brodziak@gmail.com

---

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Introducing Today's Project!

In this project, I will demonstrate how to create CodeArtifact repository for my CI/CD pipeline. I'm doing this project to learn basic concepts of CodeArtifact.

### Key tools and concepts

Services I used CodeArtifact. Key concepts I learnt include creting CodeArtifact repository, using it to store Maven packages needed to build my project. Also I learnt how to create and publish my own packages.

### Project reflection

This project took me approximately... The most challenging part was... It was most rewarding to...

This project is part three of a series of DevOps projects where I'm building a CI/CD pipeline! I'll be working on the next project...

---

## CodeArtifact Repository

CodeArtifact is a secure, central place to store all your software packages. An artifact repository gives a consistent, reliable place to store and retrieve these components. 

A CodeArtifact domain is like a folder that holds multiple repositories belonging to the same project or organization. Domains give you a single place to manage permissions and security settings that apply to all repositori

Upstream repositories are like backup libraries that the primary repository can access when it doesn't have what you need. 

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_n4o5p6q7)

---

## CodeArtifact Security

### Issue

To access CodeArtifact, we need an authorisation token. I ran into an error when retrieving a token because by default, the EC2 instance doesn't have permission to access other AWS services (including CodeArtifact). This is intentional - AWS follows the "principle of least privilege," meaning resources only get the minimum permissions they need to function.

### Resolution

To resolve the error with my security token, I created an IAM role with attached policy. This resolved the error because the policy attached to the role allows the role to get the security token.

It's security best practice to use IAM roles because it allows for granular control of oermissions by attaching one or more security policies following the rule of least privilege.

---

## The JSON policy attached to my role

The JSON policy I set up grants permission to get authentication tokens, find repository locations, and read packages from repositories and allows temporarily elevated access specifically for CodeArtifact operations.
This follows the "principle of least privilege" - granting only the minimum permissions needed to perform the required tasks, enhancing security posture.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_23rp7q8r9)

---

## Maven and CodeArtifact

### To test the connection between Maven and CodeArtifact, I compiled my web app using settings.xml

By configuring settings.xml properly, we're creating a seamless connection between Maven and CodeArtifact. Builds will automatically authenticate and pull dependencies from the right place without having to think about it again. It's one of those "set it up once, benefit forever" kinds of configurations that make a developer's life much easier.

Compiling means turning application code into executable files.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_c17eace8)

---

## Verify Connection

After compiling, I checked the CodeArtifact repository. I noticed that it contains a list of Maven packges used to compile the project.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Uploading My Own Packages

In a project extension, I also decided to create my own custom package. This is useful in situations where we create proprietary, custom, in-house code to be shared internally but keep private from the outside world. Companies use this to distribute everything from shared UI components to specialized data processing libraries without exposing their intellectual property.

To create my own package, I created a file containing my code and then created a tar.gz archive. I also generated a security hash that will be verified after someone downloads my code.

To publish the package, I used a cloud console command: 
aws codeartifact publish-package-version \
  --domain nextwork \
  --repository nextwork-devops-cicd \
  --format generic \
  --namespace secret-mission \
  --package secret-mission \
  --package-version 1.0.0 \
  --asset-content secret-mission.tar.gz \
  --asset-name secret-mission.tar.gz \
  --asset-sha256 $ASSET_SHA256
When I look at the package details in CodeArtifact, I can see
informaton about package like version, name, package status etc.

To validate my packages, I downloaded and unpacked the tar archive and opened the file.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_sm12-upload)

---

# Secure Packages with CodeArtifact

**Project Link:** [View Project](http://learn.nextwork.org/projects/aws-devops-codeartifact-updated)

**Author:** Łukasz Brodziak  
**Email:** lukasz.brodziak@gmail.com

---

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Introducing Today's Project!

In this project, I will demonstrate how to create CodeArtifact repository for my CI/CD pipeline. I'm doing this project to learn basic concepts of CodeArtifact.

### Key tools and concepts

Services I used CodeArtifact. Key concepts I learnt include creting CodeArtifact repository, using it to store Maven packages needed to build my project. Also I learnt how to create and publish my own packages.

### Project reflection

This project took me approximately... The most challenging part was... It was most rewarding to...

This project is part three of a series of DevOps projects where I'm building a CI/CD pipeline! I'll be working on the next project...

---

## CodeArtifact Repository

CodeArtifact is a secure, central place to store all your software packages. An artifact repository gives a consistent, reliable place to store and retrieve these components. 

A CodeArtifact domain is like a folder that holds multiple repositories belonging to the same project or organization. Domains give you a single place to manage permissions and security settings that apply to all repositori

Upstream repositories are like backup libraries that the primary repository can access when it doesn't have what you need. 

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_n4o5p6q7)

---

## CodeArtifact Security

### Issue

To access CodeArtifact, we need an authorisation token. I ran into an error when retrieving a token because by default, the EC2 instance doesn't have permission to access other AWS services (including CodeArtifact). This is intentional - AWS follows the "principle of least privilege," meaning resources only get the minimum permissions they need to function.

### Resolution

To resolve the error with my security token, I created an IAM role with attached policy. This resolved the error because the policy attached to the role allows the role to get the security token.

It's security best practice to use IAM roles because it allows for granular control of oermissions by attaching one or more security policies following the rule of least privilege.

---

## The JSON policy attached to my role

The JSON policy I set up grants permission to get authentication tokens, find repository locations, and read packages from repositories and allows temporarily elevated access specifically for CodeArtifact operations.
This follows the "principle of least privilege" - granting only the minimum permissions needed to perform the required tasks, enhancing security posture.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_23rp7q8r9)

---

## Maven and CodeArtifact

### To test the connection between Maven and CodeArtifact, I compiled my web app using settings.xml

By configuring settings.xml properly, we're creating a seamless connection between Maven and CodeArtifact. Builds will automatically authenticate and pull dependencies from the right place without having to think about it again. It's one of those "set it up once, benefit forever" kinds of configurations that make a developer's life much easier.

Compiling means turning application code into executable files.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_c17eace8)

---

## Verify Connection

After compiling, I checked the CodeArtifact repository. I noticed that it contains a list of Maven packges used to compile the project.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_1d79e699)

---

## Uploading My Own Packages

In a project extension, I also decided to create my own custom package. This is useful in situations where we create proprietary, custom, in-house code to be shared internally but keep private from the outside world. Companies use this to distribute everything from shared UI components to specialized data processing libraries without exposing their intellectual property.

To create my own package, I created a file containing my code and then created a tar.gz archive. I also generated a security hash that will be verified after someone downloads my code.

To publish the package, I used a cloud console command: 
aws codeartifact publish-package-version \
  --domain nextwork \
  --repository nextwork-devops-cicd \
  --format generic \
  --namespace secret-mission \
  --package secret-mission \
  --package-version 1.0.0 \
  --asset-content secret-mission.tar.gz \
  --asset-name secret-mission.tar.gz \
  --asset-sha256 $ASSET_SHA256
When I look at the package details in CodeArtifact, I can see
informaton about package like version, name, package status etc.

To validate my packages, I downloaded and unpacked the tar archive and opened the file.

![Image](http://learn.nextwork.org/surprised_maroon_fierce_chinese_gooseberry/uploads/aws-devops-codeartifact-updated_sm12-upload)

---

## Here is link to day 4 where I setup continous integration with CodeBuild
 - [7 days DevOps challenge day 4](https://github.com/lbrodziak/7-days-devops-day4)


