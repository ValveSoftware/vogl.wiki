## Persistence
If any changes are made in the settings dialog form, vogleditor will create a **vogleditor_settings.json** file to persist the data. On Unix type OSs the file will be created in the order of the following defined environment variables:

    $XDG_CONFIG_HOME/vogleditor/  
    $HOME/.config/vogleditor/
Otherwise it will be created in the current working directory.

The settings dialog form (as of this writing) has two tabs. One labeled "Startup" and the other "Groups"

## Startup tab
The Startup tab is editable and contains all settings values, either the defaults or, if a change has been saved, the data stored in the vogleditor_settings.json file. Any changes made and saved on this page won't take effect until the next session.  

<!---                                   *** Note ***
Since I didn't have permissions to upload images to the vogl wiki site, the links here are pointing to my own github wiki site. The images were uploaded by cloning via instructions at

http://stackoverflow.com/questions/10045517/embedding-images-inside-a-github-wiki-gollum-repository#answer-12453272

except using https instead of ssh:
git clone https://github.com/lawlove/vogl.wiki.git wiki

Added an images directory, copied over images, committed, and pushed. Then embedded in the wiki page by pointing to the github URL
                                      *** End Note ***
--->
![Settings dialog startup tab](https://github.com/lawlove/vogl/wiki/images/vogl-settings-startup.png)

## Groups tab  
The Groups tab UI corresponds to the "groups" data section of the Startup tab. The Groups tab allows different views for displaying the API call tree in terms of groupings. Any changes made and saved on this tab takes effect immediately.  There are three types of groupings that can be used (or a flat view if none are selected):
* <a href="#staterendergroups">**State/Render groups**</a>
* <a href="#debugmarkergroups">**Debug marker groups**</a>
* <a href="#nestedcalls">**Nested calls**</a>
* <a href="#glEnd">**Special case glEnd**</a>
  
**Note:**  
Checkboxes for **State/Render groups** and **Nest options** are mutually exclusive (except for **glBegin/glEnd** explained below). Checking one of these two checkboxes will cause the other one to be unchecked.

![Settings dialog groups tab](https://github.com/lawlove/vogl/wiki/images/vogl-settings-groups.png)

<a name="staterendergroups"></a>  
##### State/Render groups
This view accumulates API calls into either ***State changes*** or ***Render*** groups. API calls that cause a write to the framebuffer are render calls. All other API calls are considered state changes. 

If both **Debug marker groups**  and **State/Render groups** checkboxes are checked then debug marker groups take priority. State/Render collections will terminate if a debug marker group API call is initiated (e.g., glPushDebugGroup) and remain inactive until the debug marker group is terminated (in this case glPopDebugGroup)

<table>
<tr>
<td colspan="2" align="center"><i>
Unchecked State/Render and Debug marker groups
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/nostaterender-nopushdebug.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/default-tree-view.png"/>
</td>
</tr>
<tr>
<td colspan="2" align="center"><i>
State/Render groups with unchecked Debug marker groups
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/staterender-nopushdebug.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/state-render-groups.png"/>
</td>
</tr>
<tr>
<td colspan="2" align="center"><i>
With Debug marker groups checked (render API calls now contained within debug marker groups)
</i></td>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/staterender-pushdebug.png">
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/state-render-groups-debug.png">
</td>
</tr>
</table>

<!--- Above table but using markdown tables (can't do vertical alignment):
| |
|---|
| *Unchecked State/Render and Debug marker groups*
| ![Frame of API calls](https://github.com/lawlove/vogl/wiki/images/nostaterender-nopushdebug.png) ![API call tree](https://github.com/lawlove/vogl/wiki/images/default-tree-view.png)
| *State/Render groups without Debug marker groups enabled*
| ![State/Render checked](https://github.com/lawlove/vogl/wiki/images/staterender-nopushdebug.png) ![State/Render groups](https://github.com/lawlove/vogl/wiki/images/state-render-groups.png)
| *With Debug marker groups enabled (render API calls contained within debug marker groups)*
| ![State/Render with debug marker](https://github.com/lawlove/vogl/wiki/images/staterender-pushdebug.png) ![State/Render groups with marker debug groups](https://github.com/lawlove/vogl/wiki/images/state-render-groups-debug.png)
--->
<br>
<a name="debugmarkergroups"></a>
##### Debug marker groups
Allows grouping of calls for specific blocks of API call streams.  
  
<table>
<tr>
<td colspan="2" align="center"><i>
Enable nesting of glPush/PopDebugGroup
</i></td>
</tr>
<tr valign="top">
<td colspan="2">
<img src="https://github.com/lawlove/vogl/wiki/images/pushdebuggroup-settings.png"/>
<img src="https://github.com/lawlove/vogl/wiki/images/calltree-pushdebuggroup.png"/>
</td>
</tr>
<td colspan="2" align="center"><i>
Use the message argument as the group name
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/pushdebuggroup-name-settings.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/calltree-pushdebuggroup-name.png"/>
</td>
</tr>
<tr>
<td colspan="2" align="center"><i>
Hide the terminating group call
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/pushdebuggroup-hide-settings.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/calltree-pushdebuggroup-hide.png"/>
</td>
</tr>
</table>
<br>
<a name="nestedcalls"></a>
##### Nest options
Nest options are a list of checkable pairs of API calls that can be nested. When Nest options is checked, the State/Render groups checkbox is unchecked.

<table>
<tr>
<td colspan="2" align="center"><i>
Enable Nest options
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/nest-options-settings.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/nested-groups.png"/>
</td>
</tr>
</table>
<br>
<a name="glEnd"></a>
##### Special case _glEnd_
API call **glEnd** is a special case in that it is both a Render call and the terminator of a Nest option (glBegin/glEnd). This affected the decision for the initial implementation of State/Render groups and Nest options to be mutually exclusive. If both were enabled, and if glBegin/glEnd were embedded within another nest (e.g. glNewList/glEndList) within a State group, then when the glEnd API call is encountered, the State group would terminate and a new Render group would be initiated before the parent nest is terminated. This breaks the uniformity of nested calls. When the parent nest terminator (e.g., glEndList) is subsequently encountered in the new group there is no matched parent.

Even though glBegin/glEnd is listed under Nest options and the Nest options group box is unchecked when State/Render groups is checked, the status of the glBegin/glEnd checkbox will still affect how the State/Render groups view displays glBegin/glEnd API calls. If the glBegin/glEnd checkbox is *unchecked* then Render groups will only display the **glEnd** call. If the glBegin/glEnd checkbox is *checked* then Render groups will display the **glBegin/glEnd** call nest.

<table>
<tr>
<td colspan="2" align="center"><i>
State/Render groups with <b>unchecked</b> nested glBegin/glEnd calls
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/nest-options-no-glbeginend.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/state-render-groups-expanded.png"/>
</td>
</tr>
<tr valign="top">
<td colspan="2" align="center"><i>
State/Render groups with <b>checked</b> nested glBegin/glEnd calls
</i></td>
</tr>
<tr valign="top">
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/nest-options-glbeginend.png"/>
</td>
<td>
<img src="https://github.com/lawlove/vogl/wiki/images/state-render-groups-nested.png"/>
</td>
</tr>
</table>