# Test cases for version 1.5.1

<table>
<tr>
<th>test case</th>
<th>assigned</th>
<th>status</th>
<th>issues</th>
<th>notes</th>
</tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/cluster_import.html'>api/tendrl/cluster_import.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/login_as_user.html'>api/tendrl/login_as_user.rst</a></td><td>ltrilety</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/login_negative.html'>api/tendrl/login_negative.rst</a></td><td>dahorak</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/login_positive.html'>api/tendrl/login_positive.rst</a></td><td>dahorak</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/logout.html'>api/tendrl/logout.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/tasks_get_invalid_id.html'>api/tendrl/tasks_get_invalid_id.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/tasks_get_nonexistent.html'>api/tendrl/tasks_get_nonexistent.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/tasks_get.html'>api/tendrl/tasks_get.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/tasks_get_subtasks.html'>api/tendrl/tasks_get_subtasks.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/user_add.html'>api/tendrl/user_add.rst</a></td><td>fbalak</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/user_delete.html'>api/tendrl/user_delete.rst</a></td><td>fbalak</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/user_get_negative.html'>api/tendrl/user_get_negative.rst</a></td><td>fbalak</td><td> :white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/api/tendrl/user_get.html'>api/tendrl/user_get.rst</a></td><td>fbalak</td><td> :red_circle: FAIL</td><td><a href="https://github.com/Tendrl/api/issues/251">api/issues/251</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/minimal-acceptance/rpm/repoclosure.html'>minimal-acceptance/rpm/repoclosure.rst</a></td><td>dahorak</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/commons/issues/705">commons/issues/705</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/minimal-acceptance/rpm/repo_packagelist.html'>minimal-acceptance/rpm/repo_packagelist.rst</a></td><td>dahorak</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/minimal-acceptance/rpm/rpmdeplint.html'>minimal-acceptance/rpm/rpmdeplint.rst</a></td><td>fbalak</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/commons/issues/705">commons/issues/705</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/minimal-acceptance/rpm/rpmlint.html'>minimal-acceptance/rpm/rpmlint.rst</a></td><td>fbalak</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/node-agent/issues/576">node-agent/issues/576</a>, <a href="https://github.com/Tendrl/gluster-integration/issues/351">gluster-integration/issues/351</a>, <a href="https://github.com/Tendrl/commons/issues/681">commons/issues/681</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/minimal-acceptance/rpm/yum_install.html'>minimal-acceptance/rpm/yum_install.rst</a></td><td>dahorak</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/system-integration/systemd/service.tendrl_server.elementary_check.html'>system-integration/systemd/service.tendrl_server.elementary_check.rst</a></td><td>mkudlej</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/monitoring-integration/issues/77">monitoring-integration/issues/77</a>, <a href="https://github.com/Tendrl/api/issues/259">api/issues/259</a>, <a href="https://github.com/Tendrl/node-agent/issues/613">node-agent/issues/613</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/system-integration/systemd/service.tendrl_server.service_control_crash.html'>system-integration/systemd/service.tendrl_server.service_control_crash.rst</a></td><td>mkudlej</td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/system-integration/systemd/service.tendrl_server.service_control.html'>system-integration/systemd/service.tendrl_server.service_control.rst</a></td><td>mkudlej</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/monitoring-integration/issues/78">monitoring-integration/issues/78</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/system-integration/systemd/service.tendrl_server.service_enable.html'>system-integration/systemd/service.tendrl_server.service_enable.rst</a></td><td>mkudlej</td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/alerting/cluster_alerts.html'>web/alerting/cluster_alerts.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/alerting/gluster_brick_alerts.html'>web/alerting/gluster_brick_alerts.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/alerting/gluster_volume_alerts.html'>web/alerting/gluster_volume_alerts.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/alerting/host_alerts.html'>web/alerting/host_alerts.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/alerting/smtp_checks.html'>web/alerting/smtp_checks.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/alerting/snmp_checks.html'>web/alerting/snmp_checks.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/cluster_forgot.html'>web/tendrl/cluster_forgot.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/cluster_import.html'>web/tendrl/cluster_import.rst</a></td><td>dahorak</td><td></td><td><a href="https://github.com/Tendrl/ui/issues/536">ui/issues/536</a>, <a href="https://github.com/Tendrl/ui/issues/531">ui/issues/531</a>, <a href="https://github.com/Tendrl/ui/issues/528">ui/issues/528</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/gluster_brick_status.html'>web/tendrl/gluster_brick_status.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/gluster_volume_status.html'>web/tendrl/gluster_volume_status.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl-grafana/clusters_dashboard.html'>web/tendrl-grafana/clusters_dashboard.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl-grafana/gluster_bricks_dashboard.html'>web/tendrl-grafana/gluster_bricks_dashboard.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl-grafana/gluster_volumes_dashboard.html'>web/tendrl-grafana/gluster_volumes_dashboard.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl-grafana/hosts_dashboard.html'>web/tendrl-grafana/hosts_dashboard.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl-grafana/links_to_grafana.html'>web/tendrl-grafana/links_to_grafana.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/hosts_page_check.html'>web/tendrl/hosts_page_check.rst</a></td><td></td><td></td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/login_as_user.html'>web/tendrl/login_as_user.rst</a></td><td>ltrilety</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/login_negative_empty_password.html'>web/tendrl/login_negative_empty_password.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/login_negative_empty.html'>web/tendrl/login_negative_empty.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/login_negative.html'>web/tendrl/login_negative.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/login_positive_enter.html'>web/tendrl/login_positive_enter.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/login_positive.html'>web/tendrl/login_positive.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/logout.html'>web/tendrl/logout.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/multiuser_cluster_import.html'>web/tendrl/multiuser_cluster_import.rst</a></td><td>mkudlej</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/node-agent/issues/605">node-agent/issues/605</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/multiuser_login.html'>web/tendrl/multiuser_login.rst</a></td><td>mkudlej</td><td>:white_check_mark: PASS</td><td></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/user_create.html'>web/tendrl/user_create.rst</a></td><td>ltrilety</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/ui/issues/558">ui/issues/558</a><br><a href="https://github.com/Tendrl/ui/issues/559">ui/issues/559</a><br><a href="https://github.com/Tendrl/ui/issues/560">ui/issues/560</a><br><a href="https://github.com/Tendrl/ui/issues/562">ui/issues/562</a><br><a href="https://github.com/Tendrl/ui/issues/563">ui/issues/563</a></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/user_delete.html'>web/tendrl/user_delete.rst</a></td><td>mkudlej</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/ui/issues/556">ui/issues/556</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/user_edit.html'>web/tendrl/user_edit.rst</a></td><td>mkudlej</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/ui/issues/552">ui/issues/552</a>, <a href="https://github.com/Tendrl/ui/issues/553">ui/issues/553</a></td><td></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/user_password.html'>web/tendrl/user_password.rst</a></td><td>mkudlej</td><td>:red_circle: FAIL</td><td><a href="https://github.com/Tendrl/ui/issues/553">ui/issues/553</a></td><td></td></tr>
<tr><td></td><td></td><td></td><td><a href="https://github.com/Tendrl/api/issues/256">api/issues/256</a></td></tr>
<tr><td><a href='https://usmqe-testdoc.readthedocs.io/en/latest/web/tendrl/gluster_volume_profiling.html'>web/tendrl/gluster_volume_profiling.rst</a></td><td>dahorak</td><td></td><td><a href="https://github.com/Tendrl/gluster-integration/issues/405">gluster-integration/issues/405</a></td><td>the TC description is not ready yet (<a href="https://github.com/usmqe/usmqe-testdoc/pull/6">check this PR</a>)</td></tr>
</table>
