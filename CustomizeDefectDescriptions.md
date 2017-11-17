[![](https://github.com/denimgroup/threadfix/blob/master/docs/wiki/img/Wiki%20Banner.png)](https://www.threadfix.it/threadfix-community-campaign/)

## Introduction

Users can configure defect templates in ThreadFix 2.3. This page will describe the configuration process.

## Velocity Templates

ThreadFix uses a Velocity template to generate defect descriptions. Velocity has a user guide at [this link](https://velocity.apache.org/engine/releases/velocity-1.7/user-guide.html). 

## Finding the Defect Description Template

In the folder `tomcat/webapps/threadfix/velocityTemplates`, there are 3 templates. The one we want is named defectDescription.vm. If you edit this file, ThreadFix will use the updated version when it generates descriptions for defects.

### ThreadFix 2.4.1 Changes

Starting in ThreadFix 2.4.1, you can have multiple defect templates defined at once.  The original template is located at `tomcat/webapps/threadfix/velocityTemplates/defect` with the new name Classic_Description.vm.  You can place your own files in this directory with whatever changes you want.  When you submit a defect through the ThreadFix UI, you can choose between any template file in this directory.

## Samples

### Default Template

By default, ThreadFix submits defects with vulnerability information in this format (images show defects submitted to JIRA):

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/velocity_guide/velocityImage1.png)

If you check the “Include Scanner Detail” field when submitting a defect, the Scanner Detail field for the first vulnerability will be included in the beginning of the defect description, as shown here:

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/velocity_guide/velocityImage2.png)


If you look at defectDescription.vm, you can find the section that provides all of the default output:
```code
#if( $metadata.preamble && $metadata.preamble != "" )
    #header("General information")$br
    $metadata.preamble$br
    $br
#end
#set( $vulnIndex=0 )
#if( $vulnerabilities )
    #foreach( $vulnerability in $vulnerabilities )
        #if( $vulnerability.genericVulnerability && $vulnerability.surfaceLocation )
            Vulnerability\[${vulnIndex}]: #addThreadfixLink( "${baseUrl}$vulnerability.getUri()" )$br
            $vulnerability.genericVulnerability.name$br
            CWE entry: http://cwe.mitre.org/data/definitions/${vulnerability.genericVulnerability.id}.html$br
            #set( $dependencyFinding = "" )
            #set( $staticFinding = "" )
            #set( $dynamicFinding = "" )

            #set( $dependencyFinding = $dependencyFindings.get($vulnerability) )
            #set( $staticFinding = $staticFindings.get($vulnerability) )
            #set( $dynamicFinding = $dynamicFindings.get($vulnerability) )

            #if( $dependencyFinding && $dependencyFinding.getDependency() )
                #set( $refId = "" )
                #set( $refLink = "" )
                #set( $componentName = "" )

                #set( $refId = $dependencyFinding.getDependency().getRefId() )
                #set( $refLink = $dependencyFinding.getDependency().getRefLink() )
                #set( $componentName = $dependencyFinding.getDependency().getComponentName() )

                #if( $refId != "" || $componentName != "" )
                    Vulnerability dependency:$br
                    #if( $refId != "" )Reference: $refId #if($refLink != "")($refLink)#end$br#end
                    #if( $componentName != "" )Component: $componentName$br#end
                #end
            #end
            #if( $staticFinding && $staticFinding.getDataFlowElements() )
                #set( $dataFlows = "" )
                #set( $dataFlows = $staticFinding.getDataFlowElements() )

                #if( $dataFlows != "")
                    Vulnerability source file location:$br
                    #foreach( $dataFlow in $dataFlows )
                        #set( $sourceFileLocation = "" )
                        #set( $lineNumber = "" )

                        #set( $sourceFileLocation = $dataFlow.getSourceFileName() )
                        #set( $lineNumber = $dataFlow.getLineNumber() )

                        #if( $sourceFileLocation != "" )
                        File: $sourceFileLocation#if($lineNumber != "") line $lineNumber#end$br
                        #end
                    #end
                #end
            #end
            #if( $dynamicFinding && $dynamicFinding.surfaceLocation )
                #set( $url = "" )
                #set( $parameter = "" )

                #set( $url = $dynamicFinding.surfaceLocation.getUrl() )
                #set( $parameter = $dynamicFinding.surfaceLocation.parameter )

                #if( $url != "" || $parameter != "" )
                    Vulnerability attack surface location:$br
                    #if( $url != "" )URL: ${url}#end$br
                    #if( $parameter != "" )Parameter: ${parameter}#end$br
                #end
            #end

            #if($addFindingsDetails)
                #addFindingsDetails( $vulnerability )
            #end
            #set( $vulnIndex = $vulnIndex + 1 )
        #end
        $br
    #end

    #if( $customTexts.size() > 0 )
        #header("ThreadFix Custom Text:")$br
        #foreach ($customText in $customTexts)
            $customText
        #end
    #end
#end
```
The general information includes the Vulnerability Type for the submitted vulnerability, or for the first vulnerability you submit multiple vulnerabilities for a single defect.  The general information will also include Scanner Detail information if you check the corresponding box when you submit your defects.
Following that, the defect description lists each vulnerability and details about them.  Dynamic findings, static findings, and DependencyCheck findings all provide different information sets to make the defect description more useful.  The final section lists Custom Text for each vulnerability type, which you can configure in ThreadFix from the Customize ThreadFix Vulnerability Types page.

You may choose to include additional information for each vulnerability.  At the top of defectDescription.vm, change `#set( $addFindingsDetails=false )` from false to true.  This adds the following section to each vulnerability:
```code
##This part will add most of the interesting details of the findings of a vulnerability
#macro( addFindingsDetails $vulnerability )
    #if( $vulnerability.findings && !$vulnerability.findings.isEmpty() )
        #foreach( $finding in $vulnerability.findings )
            #presentIfNotNull("Scanner Detail" $finding.scannerDetail false)
            #presentIfNotNull("Scanner Recommendation" $finding.scannerRecommendation false)
            #presentIfNotNull("Attack String" $finding.attackString true)
            #presentIfNotNull("Attack Request" $finding.attackRequest true)
            #presentIfNotNull("Attack Response" $finding.attackResponse true)
            #addDataFlow($finding)
        #end
    #end
#end
```
The `presentIfNotNull` method is a way of including vulnerability details only if they exist for that vulnerability.  To use it you need 3 variables.  First you provide a string that will print before the information.  Then you specify which field you want printed (a full list of available fields are available at the bottom of this page).  If you set the final variable to "true", JIRA defect trackers will treat the field as a code block and other defect trackers will separate the section with horizontal lines.  Setting it to "false" will treat the field as plaintext.
If you enable the additional finding details, the same vulnerability defect shown above will now contain much more information by default:

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/velocity_guide/velocityImage3.png)

### Add DependencyCheck Information
There may be times when the default fields submitted with defects are not what you want.  For example, you may decide you want a little more information provided for DependencyCheck findings.  By customizing your defectDescription.vm you can get exactly the right information for your defects.  For this example we made the following changes:
```code
##This part will add most of the interesting details of the findings of a vulnerability
#macro( addFindingsDetails $vulnerability )
    #if( $vulnerability.findings && !$vulnerability.findings.isEmpty() )
        #foreach( $finding in $vulnerability.findings )
            #presentIfNotNull("Scanner Detail" $finding.scannerDetail false)
            #presentIfNotNull("Scanner Recommendation" $finding.scannerRecommendation false)
            #presentIfNotNull("Attack String" $finding.attackString true)
            #presentIfNotNull("Attack Request" $finding.attackRequest true)
            #presentIfNotNull("Attack Response" $finding.attackResponse true)
            #addDataFlow($finding)
			#if( $finding.dependency )
				#presentIfNotNull("Component File Path" $finding.dependency.componentFilePath false)
				#presentIfNotNull("Description" $finding.dependency.description false)
				#presentIfNotNull("Source" $finding.dependency.source false)
			#end
        #end
    #end
#end
```
The defect ThreadFix submitted after making these changes contained more relevant information for a DependencyCheck finding:

![](https://raw.githubusercontent.com/wiki/denimgroup/threadfix/img/velocity_guide/velocityImage4.png)

You may notice there is no “Source” section when it was included in the addFindingsDetails section.  The vulnerability used for this defect did not have any data for that field, so thanks to the `presentIfNotNull` method it was excluded with no issues.

### Full Field List
We've listed a large amount of fields in this section to customize defect submission to your liking.  Keep in mind that not every field is relevant to every vulnerability, so be sure to use checks such as the `presentIfNotNull` method when you include them.  We recommend making a backup of defectDescription.vm before making any major changes.

**Findings**

You should use these fields in the addFindingsDetails macro.
```code
$finding.createdDate
$finding.modifiedDate
$finding.attackRequest
$finding.attackResponse
$finding.attackString
$finding.authenticationRequired
$finding.calculatedFilePath
$finding.calculatedUrlPath
$finding.longDescription
$finding.markedFalsePositive
$finding.nativeId
$finding.rawFinding
$finding.scannedDate
$finding.scannerDetail
$finding.scannerRecommendation
$finding.sourceFileLocation
$finding.urlReference
$finding.scanId
$finding.vulnerabilityId
$finding.dependency.componentFilePath
$finding.dependency.componentName
$finding.dependency.cve
$finding.dependency.description
$finding.dependency.refLink
$finding.dependency.source
$finding.dependency.getRefId()
$finding.channelSeverity.name
$finding.channelVulnerability.name
$finding.getChannelNameOrNull()
```

**Vulnerabilities**

You will most likely use these fields in the first block of code, in the `#foreach( $vulnerability in $vulnerabilities )` loop.
```code
$vulnerability.closeTime
$vulnerability.foundByScanner
$vulnerability.isFalsePositive
$vulnerability.applicationId
$vulnerability.surfaceLocation.parameter
$vulnerability.surfaceLocation.path
$vulnerability.surfaceLocation.getUrl()
$vulnerability.genericSeverity.name
$vulnerability.genericSeverity.customName
$vulnerability.genericVulnerability.name
$vulnerability.genericVulnerability.customText
$vulnerability.genericVulnerability.cweId
```

**Data Flow Elements**

These fields can be used in the addDataFlow macro at the bottom of defectDescription.vm.
```code
$dataflowElement.sourceFileName
$dataflowElement.lineNumber
$dataflowElement.lineText
$dataflowElement.sequence
$dataflowElement.columnNumber
```

**Extra**

To get a link to the ThreadFix page for a vulnerability, use `${baseUrl}$vulnerability.getUri()`.

To get a link to the CWE entry for a vulnerability, use `http://cwe.mitre.org/data/definitions/${vulnerability.genericVulnerability.id}.html`