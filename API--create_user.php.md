Create a User (/api/create_user.php)

Method: POST

**Required Variables:** $user_name, $display_name, $email, $title, $phone, $password, $passwordc,

**Optional Variables:** [$comp_name, $comp_type, $comp_site, $referral, $tokenstr, $order, $admin, $add_groups,
                         $skip_activation, $primary_group_id, $captcha, $spiderbro, $csrf_token]
<table>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
    <tr>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
        <td></td>
    </tr>
</table>
If an Admin is creating a user ($admin)…
Check if a user is logged in (F&D)*
Check if CSRF** is valid (F&D)
Otherwise…
Check if Master Account is set (F&D)
Check if Registration is enabled (F&D)
Check that no user is currently logged in (F&D)
Clean the variables.
If this registration is coming from an invitation ($tokenstr)…
Check if hash relates to a specific invite. (F&D?)
Store the invite’s Organization’s ID ($org_id), their permission level for the organization ($level), and the invite’s ID ($invitee_id), flag as invite ($invitation)
If this registration is coming from an order ($order)
Flag as an enrollment order ($enroll)
If Admin is creating a user…
$title is required
Otherwise…
$title is default new user title.
If there are any errors in the variables…
addAlerts for missing required variables, store the number of errors ($error_count)
If we’re not in Admin mode
Check $spiderbro Honeypot is equal to its initial value “https://” (F&D)
If no errors ($error_count)
If Admin is creating a user and $skip_activation is true, or if it’s an invite ($invitation), or if it’s an enrollment order ($enroll)
Do not require an activation email ($require_activation)
Otherwise…
Use the global setting on whether or not an activation email is required.
Try to create the new user (/models/secure_functions.php:createUser())