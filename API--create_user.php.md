Create a User (/api/create_user.php)  **UserFrosting

<dl>
  <dt>Method:</dt>
  <dd>$POST</dd>
  </dl>
<dl>
  <dt>Required Variables:</dt>
  <dd>$user_name, $display_name, $email, $title, $phone, $password, $passwordc 
  </dd>
</dl>

<dl>
  <dt>Optional Variables:</dt>
  <dd>$comp_name, $comp_type, $comp_site, $referral, $tokenstr, $order, $admin,
      $add_groups, $skip_activation, $primary_group_id, $captcha, $spiderbro, $csrf_token  
  </dd>
</dl>

<dl>
<dt>Description:</dt>
</dl>
<dl>
  <dd>If an Admin is creating a user there must be a logged in user</dd>
  <dd> Check if Cross-Site Request Forgery (CSRF) is valid </dd>
</dl>

Otherwise 

<dl>
<dd>Check if Master Account is set and registration is enabled </dd>
<dd>check that the user is not currently logged in </dd>
<dd>Load the user creation variables </dd>
<dd>If this registration is coming from an invitation or enrollment</dd>
<dd> Check if hash relates to a specific invite. </dd>
<dd> Store the invite’s Organization’s ID, their permission level for the organization, and the </dd>
<dd>invite’s ID , flag as invite </dd>
<dd>If this registration is coming from an order </dd>
<dd>Flag as an enrollment order </dd>
<dd>IIf we're in admin mode, require title.  Otherwise, use the default title</dd>
</dd>

Otherwise…

 title is default new user title.
If there are any errors in the variables…
addAlerts for missing required variables, store the number of errors ($error_count)
If we’re not in Admin mode
Check $spiderbro Honeypot is equal to its initial value “https://” (F&D)
If no errors ($error_count)
If Admin is creating a user and $skip_activation is true, 

or if it’s an invite ($invitation), or if it’s an enrollment order ($enroll)
Do not require an activation email ($require_activation)
Otherwise…
Use the global setting on whether or not an activation email is required.
Try to create the new user (/models/secure_functions.php:createUser())