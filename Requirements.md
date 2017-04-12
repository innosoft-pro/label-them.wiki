## Functional Requirements

Functional requirements are not affecting on architecture decisions directly, 
but provide an evidence of what software will do and a baseline for thinking about 
quality attributes. For *LabelThem* we have decided to use a lightweight way to capture 
functional requirements, namely by capturing [shall statements](http://epf.eclipse.org/wikis/openup/core.tech.common.extend_supp/guidances/guidelines/writing_good_requirements_48248536.html). 
Later, from those shall requirements, we have derived a list of functional responsibilities, 
in order to distribute them to systems components during design iterations.

Shall Statement | Functional Responsibility
--------------- | -------------------------
The system shall present users with an image to be labeled | 1. Present an image from the specified source
The system shall allow users to draw polygons on the image | 2. Handle сlicks on the image <br> 3. Draw points / lines over the image <br> 4. Save points coordinates
The system shall allow users to assign a class to the labelled object | 5. Receive data from a remote server <br> 6. Parse JSON with classes <br> 7. Display classes specified for the job <br> 8. Handle user's selection of a class <br> 9. Save users selection of a class
The system shall allow users to modify points of the labelled object | 9. Handle clicks on saved points over the image <br> 10. Delete points / lines from GUI <br> 11. Delete saved points <br> 12. Draw points / lines over the image <br> 13. Save points coordinates
The system shall allow users to add parameters to the labeled object | 14. Receive data from a remote server <br> 15. Parse JSON with parameters <br> 16. Display parameters specified for the job <br> 17. Handle user's selection of parameters <br> 18. Save users selection of parameters
The system shall be able to use images from a remote dataset | 19. Configure dataset location <br> 20. Receive data from a remote server
The system shall be able to accept URL's for images from remote dataset | 21. Present an image from a remote source
The system shall allow users to specify classes for a job | 22. Specify classes for a job <br> 23. Save data on the remote server
The system shall allow user to modify the scale of the image | 24. Handle clicks on increase / decrease scale buttons <br> 25. Increase / decrease images scale <br> 26. Delete points / lines <br> 27. Draw points / lines over the image
The system shall allow users to select labeled object to modify / delete | 28. Handle the selection of the labelled object
The system shall allow users to modify class of the labeled object | 29. Delete saved users selection of a class for the labelled object. <br> 30. Handle user's selection of a class <br> 31. Save users selection of a class
The system shall allow users to modify parameters of the labeled object | 32. Delete saved users selection of parameters for the labelled object. <br> 33. Handle user's selection of parameters <br> 34. Save users selection parameters
The system shall allow users to delete selected labeled object | 
The system shall allow users to export markup as JSON | 
The system shall allow user to modify brightness of the image | 
The system shall support integration with third-party classificators | 
The system shall allow users to markup images by contours (lines) recommendation | 
The system shall suggest users the most likely class for the labeled area | 
The system shall run multiple jobs on one instance of itself | 
The system shall allow users to markup the zones on the image with scribbling on them | 
The system shall check the quality of images markup | 

After defining the scope of the system in terms of functional requirements, 
we can think about quality attributes, which will shape the architecture.

## Quality Attributes

For quality attributes, we are going to use [ISO 25010 Quality Model](http://iso25000.com/index.php/en/iso-25000-standards/iso-25010) 
as a basis for defining quality attributes.
As *labelThem* project goals include minimization of cost of dataset preparation,
increase markup quality, providing quick on demand dataset preparation, 
and providing a universal (configurable for different jobs) tool for images markup, 
we will focus on the following quality attributes and sub-characteristics 
during the design and development of our application:
* Usability (Operability, Learnabiliy, Accessability, User Error Protection)
* Performance Efficiecny (Time Behaviour)
* Reliability (Fault Tolerance)
* Maintainability (Testability)
* Functional Suitability (Functional Correctness)
* Performance Efficiency (Resource Utilization)
* Portability (Installability)

[//]: # (Usability: Operability, Learnabiliy, Accessability, User Error Protection)
[//]: # (Performance Efficiecny: Time Behaviour)
[//]: # (Reliability: Fault Tolerance, Maturity)
[//]: # (Maintainability: Testability, Modifiability, )
[//]: # (Functional Suitability: Functional Correctness)
[//]: # (Performance Efficiency: Resource Utilization)
[//]: # (Portability: Installability)

In order to have traceability between our business goals and quality attributes, 
we analyzed the business goals of *LabelThem* project, transferring them to 
engineering objectives and mapping them on quality attributes. For each quality attribute 
we came up with quality attribute scenarios, prioritized them (first value is 
a business priority – how does this goal important from a business perspective, 
and the second one is a development priority – how critical is it to implement 
this engineering objective in relation to the whole system). After that, we came 
up with architecture tactics ([Paul Clements, Felix Bachmann, Len Bass, et al., 
*Documenting Software Architecture*, 2011, p.89](https://www.amazon.com/Documenting-Software-Architectures-Views-Beyond/dp/0321552687)), 
which are techniques that an architect can use to achieve the required quality attributes. 

The resulting table is presented below:

<table>
    <tr>
        <th>
            Business Goal
        </th>
        <th>
            Engineering Objective
        </th>
        <th>
            Quality Attribute
        </th>
        <th>
             Quality Attribute Scenario
        </th>
        <th>
            Priority
        </th>
        <th>
            Tactics
        </th>
    </tr>
    <tr>
        <td rowspan="2">
            Minimize cost of dataset preparation
        </td>
        <td>
            Minimize time to markup an image
        </td>       
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
    </tr>
    <tr>
        <td>
            .   
        </td>       
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
    </tr>    
    <tr>
        <td>
            Increase markup quality
        </td>
        <td>
            .   
        </td>       
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
    </tr>
    <tr>
        <td>
            Provide quick on demand dataset preparation
        </td>
        <td>
            .   
        </td>       
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
    </tr>    
    <tr>
        <td>
            Provide a universal (configurable for different jobs) tool for images markup
        </td>
        <td>
            .   
        </td>       
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
        <td>
            .
        </td>
    </tr>    
</table>