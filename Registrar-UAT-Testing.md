While the Registrar has a way to impersonate students, this only works in the Axess/PeopleSoft context. This does not extend to our ETD application; on our side, the user (set by Shibboleth) is the staff member, not the student (`djoves` is a staff member). You can see that in the logs here:

```
I, [2020-08-12T11:52:20.100105 #17019]  INFO -- : [fb3ef170-8b3d-402b-ab90-b7f9d55d7760] [UAT EXPERIMENT] remote user: djoves@stanford.edu
I, [2020-08-12T11:52:20.100193 #17019]  INFO -- : [fb3ef170-8b3d-402b-ab90-b7f9d55d7760] [UAT EXPERIMENT] remote groups: sdr:etds-registrar-staff
```

The Registrar used to be able to act as a student in our UAT instance until we inadvertently disabled this in the 2020Q3 work cycle by removing the `etd_remote_authorization` configuration. To re-enable this, we added some logic to the authorization policy that allows users in the `sdr:etds-registrar-staff` to edit and update ETDs *only* in the UAT environment ([see the registrar_can_act_as_student submission policy](https://github.com/sul-dlss/heracles-etd/blob/main/app/policies/submission_policy.rb#L37C7-L37C35).

### Pre2020Q3 Work Cycle

The UAT environment is used by DLSS staff as well as the Registrar's staff to test pre-production changes to the ETD app. For the most part, it is the Registrar who performs these tests, and they often need the ability to act as students in order to test how messages flow back and forth between our ETD app and their systems.

Unfortunately, their systems do not seem to have a good way for them to impersonate students. It seems that every time one of them logs on, it is their own Sunet ID that is passed through to the ETD app.

For this reason, we usually leave authorization turned off in the UAT environment. In order to confirm that authorization is off, check the shared_config branch `sul-hydra-etd-uat` and/or check the uat server's `config/settings/`. If you receive a complaint that the Registrar is unable to access a submit page, this should be the first thing you check.

While we recognize that this leaves our UAT application open, we consider the security risk to be low.