# Introduction to customizing your instance of cBioPortal
<p>cBioPortal contains a number of properties that allow you to customize your cBioPortal instance. This section focuses on the skin properties, which allow you to customize the web page cosmetics, such as custom images, texts, which tabs are visible, etc. Nearly all the skins properties have defaults, which can be overwritten by changing the portal.properties file, located in {PORTAL_HOME}/src/main/resources/portal.properties. If your cBioPortal instance does not yet contain a portal.properties file, you can copy the portal.properties.EXAMPLE and edit it. </p>
Below you can find the complete list of all the available skin properties.

# cBioSkins Properties
<table>
   <tbody>
		<tr>
         <th>Name</th>
         <th>Description</th>
         <th>Default</th>
         <th>Type Allowed</th>
		</tr>
      <tr>
         <td>skin.about</td>
         <td>set the about page which can be accessed via ABOUT in the header. The html page should be placed in the content directory or in a subdirectory of the content directory. If placed in a subdirectory, the skin.about value has to contain the folder, e.g. skin.faq = myFolder/myAbout.html</td>
         <td>about_us.html</td>
         <td>text</td>
      </tr>
		<tr>
			<td>skin.authorization_message</td>
			<td>sets the authorization message that appears after an unsuccessful login</td>
			<td>Access to this portal is only available to authorized users at Memorial Sloan Kettering Cancer Center.  [&lt;a href="http://bit.ly/ZevaHa"&gt;Request Access&lt;/a&gt;].</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.blurb</td>
			<td>sets the main text on the index page</td>
			<td>Text for public cBioPortal.org.</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.custom_header_tabs</td>
			<td>defines custom tabs to be added to the header. For each page to be added, two values have to be provided. The first is the page, the second the tab-title. e.g. skin.custom_header_tabs=networks.jsp, Networks, oncoprinter.jsp, Oncoprinter</td>
			<td></td>
			<td>comma separated text</td>
		</tr>
		<tr>
			<td>skin.data_sets_footer</td>
			<td>sets the text that is shown below the number of samples, after clicking on the "DATA SETS" tab in the header.</td>
			<td>The portal currently contains data from the following cancer genomics studies.  The table below lists the number of available samples per data type and tumor.</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.data_sets_header</td>
			<td>sets the text that is shown below the Data Sets title, after clicking on the "DATA SETS" tab in the header. By adding &lt;NUM_CANCER_STUDIES&gt; to the text, the number of cancer studies is inserted</td>
			<td>Data sets of TCGA studies were downloaded from Broad Firehose (http://gdac.broadinstitute.org) and updated monthly. In some studies, data sets were from the TCGA working groups directly.</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.email_contact</td>
			<td>sets the contact email address for Questions and feedback, located in the footer.</td>
			<td>cbioportal at googlegroups dot com</td>
			<td>Specify as name at somewhere dot extension or as name@somewhere.extension</td>
		</tr>
      <tr>
         <td>skin.examples_right_column</td>
         <td>set the Examples Queries section in the right navigation bar. The html page should be placed in the content directory or in a subdirectory of the content directory. If placed in a subdirectory, the skin.examples_right_column value has to contain the folder, e.g. skin.examples_right_column = myFolder/myExamples.html</td>
         <td>examples.html</td>
         <td>text</td>
      </tr>
      <tr>
         <td>skin.faq</td>
         <td>set the faq page which can be accessed via FAQ in the header. The html page should be placed in the content directory or in a subdirectory of the content directory. If placed in a subdirectory, the skin.faq value has to contain the folder, e.g. skin.faq = myFolder/myFAQ.html</td>
         <td>faq.html</td>
         <td>text</td>
      </tr>
		<tr>
			<td>skin.footer</td>
			<td>sets the footer text. The text will be appended to the already existing cBioPortal link</td>
			<td>| &lt;a href="http://www.mskcc.org/mskcc/html/44.cfm"&gt;MSKCC&lt;/a&gt; | &lt;a href="http://cancergenome.nih.gov/"&gt;TCGA&lt;/a&gt;</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.login.contact_html</td>
			<td>sets the feedback message which appears after a failed login attempt</td>
			<td>If you think you have received this message in error, please contact us at &lt;a style=\"color:#FF0000\" href=\"mailto:cbioportal-access@cbio.mskcc.org\"&gt;cbioportal-access@cbio.mskcc.org&lt;/a&gt;</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.login.saml.registration_html</td>
			<td>sets the button text for saml login</td>
			<td>Sign in with MSK</td>
			<td>Any HTML text</td>
		</tr>
      <tr>
         <td>skin.news</td>
         <td>set the news page which can be accessed via NEWS in the header. The html page should be placed in the content directory or in a subdirectory of the content directory. If placed in a subdirectory, the skin.news value has to contain the folder, e.g. skin.news = myFolder/myNews.html</td>
         <td>news.html</td>
         <td>text</td>
      </tr>
		<tr>
			<td>skin.patient_view.show_clinical_trials_tab</td>
			<td>show the "Clinical Trials" tab in the patient view</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.patient_view.show_drugs_tab</td>
			<td>show the "Drugs" tab in the patient view</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.right_logo</td>
			<td>sets the right logo in the header. Logo should be placed in the images directory or in a subdirectory of the images directory. If placed in a subfolder, the skin.right_logo value has to contain the folder, e.g. skin.right_logo = myFolder/myImage.jpg</td>
			<td>mskcc_logo_3d_grey.jpg</td>
			<td>text</td>
		</tr>
		<tr>
			<td>skin.right_nav.show_data_sets</td>
			<td>show the "Data Sets" section in the right navigation bar</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.right_nav.show_examples</td>
			<td>show the "Example Queries" section in the right navigation bar</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.right_nav.show_testimonials</td>
			<td>show the "What People are Saying" section in the right navigation bar</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.right_nav.whats_new_blurb</td>
			<td>set the content of the "What’s New" section in the right navigation bar</td>
			<td>Text for public cBioPortal.org.</td>
			<td>Any HTML text</td>
		</tr>
		<tr>
			<td>skin.show_about_tab</td>
			<td>show the "ABOUT" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_data_tab</td>
			<td>show the "DATA SETS" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_faqs_tab</td>
			<td>show the "FAQ" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_news_tab</td>
			<td>show the "NEWS" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_r_matlab_tab</td>
			<td>show the "R/MATLAB" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_tools_tab</td>
			<td>show the "TOOLS" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_tutorials_tab</td>
			<td>show the "TUTORIALS" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_visualize_your_data_tab</td>
			<td>show the "VISUALIZE YOUR DATA" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.show_web_api_tab</td>
			<td>show the "WEB API" tab in the header</td>
			<td>true</td>
			<td>true / false</td>
		</tr>
		<tr>
			<td>skin.tag_line_image</td>
			<td>sets the tag line image in the header. The image should be placed in the images directory or in a subdirectory of the images directory. If placed in a subdirectory, the skin.tag_line_image value has to contain the folder, e.g. skin.tag_line_image = myFolder/myImage.jpg</td>
			<td>tag_line.png</td>
			<td>text</td>
		</tr>
		<tr>
			<td>skin.title</td>
			<td>sets the title of the site / name of the browser tab. E.g. when navigating to About Us with the default setting, the title becomes "cBioPortal for Cancer Genomics::About Us"</td>
			<td>cBioPortal for Cancer Genomics</td>
			<td>text</td>
		</tr>
   </tbody>
</table>

# Creating your own news/about/FAQ/or Examples page
Creating you own news/about/FAQ or Examples page involves three steps. For example, to create your own news page:

1. Copy {PORTAL_HOME}/portal/src/main/webapp/content/news.html to news_XXXX.html
2. Modify news_XXXX.html as needed.
3. Edit the portal.properties file and change the skin.news property, giving it the name of your news HTML component.

