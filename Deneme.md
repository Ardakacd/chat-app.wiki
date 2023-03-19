# User Requirements
<details><summary> <b>1.1.1</b> Event</summary>
    <ul>
       <li> <b>1.1.1.1</b> Users should be able to create online/physical events </li>
       <li> <b>1.1.1.2</b> Users shall add a title and description for their events </li>
       <li> <b>1.1.1.3</b> Users should be able to add images to their events </li>
       <li> <b>1.1.1.4</b> Users should be able to add tags to their events </li>
       <li> <b>1.1.1.5</b> Users shall add a participation link and a time  for their online events </li>
       <li> <b>1.1.1.6</b> Users shall add location details of the event via "geotagging" and time details for their physical events </li>
       <li> <b>1.1.1.7</b> Users should be able to edit their event details </li>
       <li> <b>1.1.1.8</b> Users should be able to delete their event </li>
       <li> <b>1.1.1.9</b> Users should be able to join online/physical events </li>
       <li> <b>1.1.1.10</b> User shall see the information about the events </li>
       <li> <b>1.1.1.11</b> Users should be able to follow events </li>
       <li> <b>1.1.1.12</b> Users should be able to unfollow events </li>
       <li> <b>1.1.1.13</b> Users should be able to upvote/downvote the events </li>
       <li> <b>1.1.1.14</b> Users should be able to sort the events with respect to some/any criteria </li>
       <li> <b>1.1.1.15</b> Users should be able to follow/unfollow events with specific tags. </li>
       <li> <b>1.1.1.16</b> Users should be able to report an event </li>
       <li> <b>1.1.1.17</b> Users should be able to comment about events </li>
       <li> <b>1.1.1.18</b> Users should be able to comment on another comment </li>
       <li> <b>1.1.1.19</b> Users should be able to add images  to their comments </li>
       <li> <b>1.1.1.20</b> Users should be able to edit their comments </li>
       <li> <b>1.1.1.21</b> Users should be able to delete their comments </li>
       <li> <b>1.1.1.22</b> Users should be able to upvote/downvote other comments </li>
       <li> <b>1.1.1.23</b> Users should be able to report a comment </li>
       <li> <b>1.1.1.24</b> Users shall receive notification about the event he/she follows (notification inbox) </li>
       <li> <b>1.1.1.25</b> Users shall receive notification when his/her comments get replied by another user (notification inbox) </li>
       <li> <b>1.1.1.26</b> Post owners shall receive a notification from admin if their event is deleted </li>
       <li> <b>1.1.1.27</b> Comment owners shall receive a notification from admin if their comment is deleted </li>
       <li> <b>1.1.1.24</b> Admins shall get a notification after an event is reported </li>
       <li> <b>1.1.1.25</b> Admins shall get a notification after a comment is reported </li>
       <li> <b>1.1.1.26</b> Admins shall be able to delete any event (if required) </li>
       <li> <b>1.1.1.27</b> Admins shall be able to delete any comment (if required) </li>
    </ul>
</details>

# System Requirements

<details><summary>1.2.1 Event</summary>
    <ul>
       <li> 1.2.1.1 System shall show the number of upvotes and downvotes given to a event </li>
       <li> 1.2.1.2 System shall show the number of comments that has made to a event </li>
       <li> 1.2.1.3 System shall show the number of upvotes and downvotes given to a comment </li>
       <li> 1.2.1.4 System shall sort comments according to their upvote/downvote ratio </li>
       <li> 1.2.1.5 System shall delete all the comments if the corresponding event is deleted </li>
    </ul>
</details>

<details><summary>1.2.x Annotations</summary>
    <ul>
      <li> 1.2.x.1 System shall support users to annotate some context using text or image annotation to clarify any points or to bookmark </li>
      <li> 1.2.x.2 System shall support text annotations that include URI that should serve as a hyperlink </li>
      <li> 1.2.x.3 System shall support links to semantic resources that provide detailed information related to the resource  </a></li>
      <li> 1.2.x.4 System shall emphasize annotations via highlighting annotated portion of texts or featuring relevant annotated images</li>
    </ul>
</details>

<details><summary>1.2.x Recommendations</summary>
    <ul>
      <li> 1.2.x.1 System shall track users' activities for recommendation </li>
<li> 1.2.x.1 System shall recommend an <b><i>event</i></b> to the user if there exist a match between categories/topics that user is interested in and tags that <b><i>event</i></b> have </li>
<li> 1.2.x.1 System shall recommend an <b><i>forum</i></b> to the user if there exist a match between categories/topics that user is interested in and tags that <b><i>forum</i></b> have</li>  </a>
<li> 1.2.x.1 System shall recommend an <b><i>group</i></b> to the user if there exist a match between categories/topics that user is interested in and tags that <b><i>group</i></b> have </li>
    </ul>
</details>


# Non Functional Requirements (2)
<details><summary>2.1 Privacy</summary>
    <ul>
       <li> 2.1.1 Platform shall follow the rules defined by <a href="https://gdpr.eu/">GDPR</a> and <a href="https://www.kvkk.gov.tr/">KVKK </a></li>
       <li> 2.1.2 Platform shall only register users who accept the Privacy Policy and User agreement </li>
       <li> 2.1.3 Platform shall consider ethical concerns, such as protecting personal information, contact information, adherence to copyrights, and licensing considerations </li>
    </ul>
</details>

<details><summary>2.2 Security</summary>
    <ul>
       <li> 2.2.1 Platform shall encrypt all sensitive information(including password) prior to storing in database </li>
       <li> 2.2.2 Platform shall generate a <a href="https://jwt.io/">JWT</a> token for every user   </li>
       <li> 2.2.3 Api endpoints shall check JWT token to authenticate valid users requests     </li> 
       <li> 2.2.4 Platform shall prevent well known attacks like <a href="https://en.wikipedia.org/wiki/Cross-site_scripting">Cross-site scripting</a> or <a href="https://en.wikipedia.org/wiki/SQL_injection">Sql injection</a>      </li> 
       <li> 2.2.5 Platform shall have a SSL certificate </li>
       <li> 2.2.6 Platform shall support HTTPS protocol </li>
    </ul>
</details>

<details><summary>2.3 Performance & Reliability</summary>
    <ul>
       <li> 2.3.1 Platform shall satisfy at least 1000 user interactions simultaneously </li>
       <li> 2.3.2 Platform shall keep information of at least 10000 users </li>
       <li> 2.3.3 Platform shall respond to a request within at most 2 seconds, excluding the external factors like network delays</li>
       <li> 2.3.4 Platform uptime shall be at least 99%   </li>
    </ul>
</details>

<details><summary>2.4 Portability</summary>
    <ul>
       <li> 2.4.1 Platform should be accessed via a mobile application </li>
       <li> 2.4.2 Platform should be accessed via web browsers such as Chrome, Firefox, Safari, Edge and Opera </li>
    </ul>
</details>

<details><summary>2.5 Accessibility</summary>
    <ul>
       <li> 2.5.1 Platform shall support English language   </li>
       <li> 2.5.2 Platform shall support <a href="https://en.wikipedia.org/wiki/UTF-8">UTF-8</a> variable length character encoding   </li>
    </ul>
</details>


<details><summary>2.6 Standards</summary>
    <ul>
      <li> 2.6.1 Annotations shall comply with the <a href="https://www.w3.org/TR/annotation-model/"> W3C Web Annotation Data Model </a> and follow <a href="https://www.w3.org/standards/"> W3C standards </a> </li>
      <li> 2.6.2 Implementation of geolocation shall be compliant with the guidelines of <a href="https://www.w3.org/wiki/GeoInfo"> W3C GeoInfo  </a></li>
    </ul>
</details>