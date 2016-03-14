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
<dl>
<dd>Check for missing required variables, If any missing, store the number of errors and create alerts</dd>
<dd>If we’re not in Admin mode check spiderbro Honeypot for possible spam</dd>
<dd>If no errors and Admin is creating a user and skip_activation is true, or if it’s an invite ,</dd> 
<dd>or if it’s an enrollment order, Do not require an activation email</dd>
</dl> 
Otherwise…
<dl>
<dd>If Admin is not creating the user use the global setting on whether or not an activation email is required.</dd>
<dd> execute /models/secure_functions.php:createUser() to create new user</dd>
<dd> Create organization, CRM organization, sender profile</dd>
<dd> Send notification of Account creation</dd>
</dl>
