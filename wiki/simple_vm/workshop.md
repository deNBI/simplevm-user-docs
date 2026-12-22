# Workshop management

You can manage your workshops conveniently with SimpleVM.
Create workshops in your SimpleVM project, add users and tutors, and launch virtual machines
for your users with a few clicks.

On this page, you learn:

- How to create and manage a workshop.
- How to start instances for your workshop participants.
- How to inform your participants about their machines.
- Good general practices and tips for workshop and vm management.

## Requirements

Only administrators in a SimpleVM project with workshops activated can use the workshop tools.<br>
If you have no SimpleVM project, you need to apply for a SimpleVM project with `Workshop` marked,
see the [Portal]({{extra.cloud_portal_wiki_link}}portal/allocation/) wiki page for more information about the application process.

![allocation_workshop](./img/workshop/checkbox.png)

If you have a SimpleVM project without workshop activated, but would like to conduct one in the context of your 
project, contact the de.NBI helpdesk at [cloud-helpdesk@denbi.de](mailto:cloud-helpdesk@denbi.de).

## Create a new workshop

![new_workshop_sidebar](./img/workshop/new_workshop_sidebar.png){align=left}

All project administrators can manage workshops within the SimpleVM portal once your SimpleVM project got
approval.<br>


To create a new workshop for your project click `YOUR_PROJECT_NAME` in the sidebar and select `Create a new workshop`.

???+ question "I can't see the tab in the sidebar"
    The workshop section is only visible if:
    
    - You are an administrator of a SimpleVM project.
    - The SimpleVM project has workshop capability activated.
    
    If you satisfy both conditions and still not see the tab, contact the [cloud-helpdesk@denbi.de](mailto:cloud-helpdesk@denbi.de).

This will open a new page with a workshop creation formular:
![workshop-formular](./img/workshop/new_workshop_formular.png)


???+ question "Why the shortname?"
    The shortname of your workshop appears in the workshop vm names and research environment URLs to
    better differentiate between workshops.

???+ info "Workshop resource consumption"
    Workshops share the available SimpleVM project resources. If you have maximum 10 vms available,
    you can't start more than 10 vms across all workshops running in that SimpleVM project.

Upon submitting the workflow form, you will be automatically redirected to the Workshop Overview. Additionally, the Workshop will also be visible in the sidebar for quick access.



## Workshop Overview

![workshop-overview](./img/workshop/workshop_overview.png)
/// caption
The workshop overview page
///

![workshop-overview](./img/workshop/workflow.png)
/// caption
Step by step on the overview tab. Here you can see our recommended step for a smooth workshop. Further information on how to start a workshop can be found on this page or you can click on each step's respective wiki links.
///
### Participants and Tutors

???+ warning "Requirements for participants"
    Please consider: Regardless of whether you will be hosting workshops on machines accessible via a browser (i.e., a research environment) or on machines that participants will access via SSH: In all cases, participants must set and confirm their Unix name; it will not be possible to start VMs for those participants or grant them access until the Unix name has been set.

#### Template
Participants need a template virtual machine from which workshop instances will be based on. 

#### Registration
You can open the registration for the workshop via the `Create Invitation` button.
This will create a link which you can share, where participants can request a registration.
![workshop-invitation](./img/workshop/workshop_invitation_link.png)
/// caption
Workshop overview page with invitation link under the workshop title
///

The user can then request a registration:
![workshop-registration](./img/workshop/workshop_registration.png)


And a Project Admin can approve/decline the registration:
![workshop-regi_tutor](./img/workshop/workshop_reg_tutor.png)

Additional Workshop Tutors can be set via the Tutors Tab;

![workshop-add-tutor](./img/workshop/add_tutors.png)
???+ info "Tutors"
    Only project members can be set as tutors!


#### Start virtual machines for your participants

At your workshop overview select "Create Workshop instances".

![new_instance_workshop](./img/workshop/workshop_new_instances.png)  

This will open the vm creation formular for the workshop:

![workshop_vms_form](./img/workshop/workshop_vms_form.png)  
/// caption
VM creation formular for a workshop
///


Select a flavor.
See [Flavors]({{extra.cloud_portal_wiki_link}}Concept/flavors/) for more information about flavors.<br>
Select an image.
See [Images and Snapshots](snapshots.md) for more information about images and snapshots.<br>
Optionally, select a research environment template.
See [Research environments](customization.md#research-environments) for more information about browser-based
research environments.<br>
Optionally, you can attach a volume to the participant machines.

![attach-new-volume](./img/workshop/attach_new_volume.png)
/// caption
Attaching a new volume for participant machines
///

A new volume will be created and attached for each participant machine with the given configurations.

![attach-existing-volume](./img/workshop/attach_existing_volume.png)
/// caption
Attaching an existing volume for participant machines
///

You can also choose to attach one of your own existing volumes. In this case, your volume will be cloned multiple
times and attached to each participant machine with the given configurations.


??? tip "Base image with template versus research environment image"
    de.NBI Cloud provides images with a research environment installed.
    Virtual machines with pre-build images start faster than base images with a selected template.

Select the participants you want to start vms for.
You may start as many virtual machines for a participant as you have resources.


The machine name, and the research environment URL, have the form 
`<WORKSHOP-SHORTNAME><PARTICIPANT-LASTNAME><PARTICIPANT-FIRSTNAME>`, and have a maximum of 25 characters.<br>
The startup process puts the public SSH key of your workshop tutors and project admins on every workshop vm.
This enables your workshop tutors to connect to a workshop vm if required.<br>
The research-environment is accessible by the participant, and the tutors who started the virtual machine.
<br>
Before starting the workshop vms, you need to confirm your responsibility for the machines.
After starting, a redirect takes you to the workshop instance overview where you find more information about the status
of your machines.

![vm_overview](./img/workshop/workshop_vm_list.png)
/// caption
List of the created participant machines
///

#### Start unassigned instances

It is also possible to start a workshop instance without assigning a participant on instance creation.  

You would see this section after selecting flavor and base image:

![Input unassigned](./img/unassigned_instances/pick_unassigned.png)

You can input how many unassigned instances you'll need and you will directly see on the creation summary if you have enough space for that amount of instances. Creation of assigned instances simultaneously will still be possible.

You can click on Create Instance button to start the desired instances. 
The unassigned instance would appear on the list.

![unassigned instance](./img/unassigned_instances/unassigned_vm.png)
/// caption
Unassigned instance in a list
///

##### Assigning Instance to a Participant

After the creation you can assign this unassigned instance to a user. Please keep in mind that every instance is only allowed one user. The to be added user has to be registered as a participant or tutor of this workshop first.

To assign a participant to an instance, click on the button shown on the instance card:

![assign participant button](./img/unassigned_instances/unassigned_button.png)
/// caption
Click on the marked button
///

You will then be redirected to a popup with a list of workshop participants:

![participant popup](./img/unassigned_instances/participant_popup.png)

Click on the select button to assign instance to the user. The confirmation modal will be shown and the user will be assigned once you click on 'Yes'.

Assigned VMs would then be renamed according to the participant's name.

![renamed vm](./img/unassigned_instances/renamed_vm.png)

#### Multiple assignment of unassigned workshop VMs

![mult_assign](../img/instance_overview/mult_assign_button.png)

If you have several unassigned instances, you can assign them to participants in a single step instead of one by one.

Click the "Assign Mutiple VMs" button to open the batch-assignment modal. The modal shows:

- The available unassigned VMs, grouped by flavor and image.
- The list of workshop participants (and tutors) who do not yet have an instance.

Select the participants you want to assign, pick the VM type they should receive, and click Assign. Each selected participant is given one of the matching unassigned VMs, and the VMs are automatically renamed according to the participant's name.

???+ info "Good to know"
    - Every instance can only be assigned to one user.
    - Users must already be registered as a participant of the workshop before they appear in the modal.
    - If there are fewer unassigned VMs than selected participants, only as many assignments as available VMs will be made.

![mult_assign](../img/instance_overview/mult_assign_modal.png)
/// caption
The multiple assignment modal
///

#### Inform participants about their instances

Select specific or all vms and click `Send Information Mails` to inform the corresponding participants with a virtual machine about their virtual machines details and 
how to access it.<br>


???+ question "Who sends the E-Mail and who gets it?"
    The [cloud@denbi.de](mailto:cloud@denbi.de) address sends an E-Mail to the preferred E-Mail address of each
    participant. Each user can change their preferred E-Mail address on their [profile page](../simple_vm/keypairs.md#key-handling-on-profile-page).

#### Send additional information to participants about their instances

![custom mail button](./img/workshop/custom_mail_button.png)

In addition to `Send Information Mails` which send a templated email, you can inform participants using a fully customized message by clicking `Send Custom Mails`. This opens the email modal where you can define your own subject and message body. The editor supports predefined keys that can be used as variables (for example, instance details or access information).

![custom mail modal](./img/workshop/custom_mail_modal.png)



### Clean up a workshop
Select the workshop you want to end and click `Delete Workshop`.
This deletes the workshop and all instances started for this workshop. Created volumes and snapshots remain.

???+ info "Volume resources"
    Keep in mind that volumes, that remain after cleaning up a workshop, occupy your allocated volume resources.
    If you want to free the resources, you need to 
    [apply for more resources]({{extra.cloud_portal_wiki_link}}portal/modification/#resource-modifications) or 
    delete the remaining [volumes](volumes.md) manually.




## Prepare data for your participants

Often, workshop participants need access to the same data.
SimpleVM projects can't duplicate or snapshot volumes yet.<br>
Because it's important that your participants can access the same data, and creating each volume
is time-consuming, you can contact us at [cloud-helpdesk@denbi.de](mailto:cloud-helpdesk@denbi.de).
We create copies of your prepared volume for you and assign them to your project.

## Best Practices

### Add participants beforehand

You should add participants to your project a couple of days before your workshop starts.
They need an account for the de.NBI Cloud Portal, otherwise you can't add them.
You can send them a link to the [registration wiki]({{extra.cloud_portal_wiki_link}}registration) where they can read about the
registration process.<br>
Sometimes, participants can have trouble registering.
Having them register beforehand, so you can add them, helps for a smoother workshop start.

Although we recommend that our users authenticate via our standard registration process, we understand that this can be more of a hurdle for users who have only registered for a workshop. For this reason, we would like to point out that LifeScience AAI offers the possibility of so-called hostel accounts. These accounts work with a simple username-password scheme and allow your participants to register very easily and quickly.

For the creation of such a hostel account, you can give the following link to your participants:
[https://signup.aai.lifescience-ri.eu/non/registrar/?vo=lifescience_hostel&targetnew=https%3A%2F%2Flifescience-ri.eu%2Faai%2Fhow-use&targetexisting=https%3A%2F%2Flifescience-ri.eu%2Faai%2Fhow-use&targetextended=https%3A%2F%2Flifescience-ri.eu%2Faai%2Fhow-use](https://signup.aai.lifescience-ri.eu/non/registrar/?vo=lifescience_hostel&targetnew=https%3A%2F%2Flifescience-ri.eu%2Faai%2Fhow-use&targetexisting=https%3A%2F%2Flifescience-ri.eu%2Faai%2Fhow-use&targetextended=https%3A%2F%2Flifescience-ri.eu%2Faai%2Fhow-use)


### Start machines before the workshop starts

You should start machines for your participants before your workshop begins.
Depending on your vm configuration, starting many vms can take a couple of minutes.
In rare cases, starting a vm can fail, or a snapshot can be faulty.
Starting them beforehand, and making sure they run correctly, helps for a smoother workshop start 
and prevents troubleshooting when you actually want to conduct your workshop.

### Clone your volume to use for workshop machines

You can start a machine with your own volume for all participants to provide additional or
customized file data. Copies of your volume are made and attached to every participant's machine
respectively. (See also [here](workshop.md#start-virtual-machines-for-your-participants).)
In case this progress fails, it might affect the original volume you are using,
you should therefore clone your volume beforehand hand use the cloned copy for starting participant
machines.

### Explain SSH keys

???+ info
    Please ignore this paragraph if your participants don't need to connect to their machines with SSH.

You should explain to your participants the basics of an SSH keypair.
Many participants don't know what an SSH keypair is.
It may happen that participants lose their private key, mix up public and private keys, or
try to use unrelated private and public keys.
This can lead to your participants losing access to their vm.<br>
Your participants can set their public key or create a keypair on their 
[profile page]({{extra.cloud_portal_wiki_link}}portal/user_information/#ssh-key).
Make sure they download the private key when they create an SSH keypair and save it on their computers,
the de.NBI Cloud Portal only stores the public key.

???+ tip "Have your administrators set their public key"
    Make sure the administrators of your project have their SSH key set.
    Starting virtual machines for your participants requires a public key from every administrator.

## Troubleshooting problems

### Updates on Guacamole based VMs
![update_issues](./img/guacamole/update_guacamole.png)

Automatic or manually triggered updates on the machines can cause problems with Guacamole. If you see a message like the one in the screenshot above, it means that the connection to the Guacamole service is not possible after updating packages and/or kernel versions of your VM's operating system.
Restarting the virtual machine, either via the graphical interface in SimpleVM or by sending a reboot command on the VM command line, will resolve the issue. Guacamole will be usable again as usual after restarting the VM.


### Contact

If you experience troubles, have feedback, or have a special request, 
contact us at [cloud-helpdesk@denbi.de](mailto:cloud-helpdesk@denbi.de).
