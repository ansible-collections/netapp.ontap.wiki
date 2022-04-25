This page list which ONTAP Api the Ansible modules currently support. 
Most ansible modules will have REST support, any modules that will not support Rest will be called out below.

###Notes
1. even if REST support is added, some options that were available with ZAPI may not be supported in REST.
2. new options may be added in REST, but not in ZAPI.
3. `na_ontap_rest_cli` and `na_ontap_rest_info` should be used in preference to `na_ontap_command` and `na_ontap_info`, but the output formats are different.

 Module | Zapi Support | Rest Support | Ansible Version added | Minimum ONTAP version for Rest |  Note |
| ----------- | ----------- |  ----------- | ----------- |----------- | ----------- |
| na_ontap_active_directory                 | Yes | No | | | No REST equivalent |
| na_ontap_aggregate                        | Yes | Yes | 21.16.0 | 9.6 |
| na_ontap_autosupport                      | Yes | Yes | 21.5.0 | 9.6 |
| na_ontap_autosupport_invoke               | Yes | Yes | 21.4.1 | 9.6 |
| na_ontap_broadcast_domain                 | Yes | Yes | 21.15.0 | 9.6 |
| na_ontap_broadcast_domain_ports           | Yes | No | | | Deprecated, use na_ontap_ports |
| na_ontap_cg_snapshot                      | Yes | No | | | No REST equivalent |
| na_ontap_cifs                             | Yes | Yes | 21.17.0 | 9.6 |
| na_ontap_cifs_acl                         | Yes | Yes | 21.17.0 | 9.6 |
| na_ontap_cifs_local_group_member          | Yes | Yes | 21.2.0 | 9.6 |
| na_ontap_cifs_local_user_modify           | Yes| Yes | 21.4.0 | 9.6 |
| na_ontap_cifs_local_user_set_password     | Yes | | | |
| na_ontap_cifs_server                      | Yes | Yes | 21.16.0 | 9.6 |
| na_ontap_cluster                          | Yes | Yes | 21.12.0 | 9.6 |
| na_ontap_cluster_ha                       | Yes | | | |
| na_ontap_cluster_peer                     | Yes | Yes | 21.17.0 | 9.6 |
| na_ontap_command                          | Yes | No | | | ZAPI only, requires console access and cluster admin permissions |
| na_ontap_debug                            | Yes | Yes | 21.1.0 | 9.6 | This module check for common error and connection issues |
| na_ontap_disk_options                     | No | Yes | 21.4.0 | 9.6 | | 
| na_ontap_disks                            | Yes | Yes | 21.7.0 | 9.6 |
| na_ontap_dns                              | Yes | Yes | 20.1.0 | 9.6 |
| na_ontap_domain_tunnel                    | No | Yes | 21.3.0 | 9.7 | | 
| na_ontap_efficiency_policy                | Yes | Yes | 21.18.0 | 9.8 |
| na_ontap_export_policy                    | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_export_policy_rule               | Yes | Yes | 21.15.0 | 9.6 |
| na_ontap_fcp                              | Yes | Yes | 21.14.0 | 9.6 |
| na_ontap_fdsd                             | No | Yes | 21.8.0 | 9.6 |
| na_ontap_fdsp                             | No | Yes | 21.8.0 | 9.6 |
| na_ontap_fdspt                            | No | Yes | 21.8.0 | 9.6 |
| na_ontap_fdss                             | No | Yes | 21.8.0 | 9.6 |
| na_ontap_file_directory_policy            | Yes | | | |
| na_ontap_firewall_policy                  | Yes | No | | | No REST equivalent, use na_ontap_service_policy module.
| na_ontap_firmware_upgrade                 | Yes | Yes | 21.15.0 | 9.6 |
| na_ontap_flexcache                        | Yes | Partial | | 9.9.1 | Only some options have rest support
| na_ontap_fpolicy_event                    | Yes | Yes | 21.4.0 | 9.6 |
| na_ontap_fpolicy_ext_engine               | Yes | Yes | 21.4.0 | 9.6 |
| na_ontap_fpolicy_policy                   | Yes | Yes | 21.3.0 | 9.6 |
| na_ontap_fpolicy_scope                    | Yes | Yes | 21.4.0 | 9.6 |
| na_ontap_fpolicy_status                   | Yes | Yes | 21.4.0 | 9.6 |
| na_ontap_igroup                           | Yes | Partial| | 9.9.1 | Only some options have rest support
| na_ontap_igroup_initiator                 | Yes | Yes | 21.19.0 | 9.6 |
| na_ontap_info                             | Yes | No | | | ZAPI only, use na_ontap_rest_info for rest |
| na_ontap_interface                        | Yes | Yes | 21.13.0 | 9.7 | Requires use_rest: always |
| na_ontap_ipspace                          | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_iscsi                            | Yes | Yes | 21.19.0 | 9.6 |
| na_ontap_iscsi_security                   | No | Yes | 19.10.0| 9.6 |
| na_ontap_job_schedule                     | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_kerberos_realm                   | Yes | | | |
| na_ontap_ldap                             | Yes | | | |
| na_ontap_ldap_client                      | Yes | | | |
| na_ontap_license                          | Yes | Yes | 21.15.0 | 9.6 |
| na_ontap_log_forward                      | Yes | Yes | 21.2.0 | 9.6 |
| na_ontap_login_messages                   | Yes | Yes | 21.1.0 | 9.6 |
| na_ontap_lun                              | Yes | Yes | 21.18.0 | 9.6 | san_application_template requires 9.7, space_allocation requires 9.10
| na_ontap_lun_copy                         | Yes | | | |
| na_ontap_lun_map                          | Yes | Yes | 21.17.0 | 9.6 |
| na_ontap_lun_map_reporting_nodes          | Yes | | | |
| na_ontap_mcc_mediator                     | No | Yes | 20.9.0 | 9.8 |
| na_ontap_metrocluster                     | No | Yes | 20.9.0 | 9.8 |
| na_ontap_metrocluster_dr_group            | No | Yes | 20.11.0 | 9.8 |
| na_ontap_motd                             | Yes | No | | | Module is deprecated. Use the na_ontap_login_messages module |
| na_ontap_name_service_switch              | Yes | | | |
| na_ontap_ndmp                             | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_net_ifgrp                        | Yes | Yes | 21.14.0 | 9.6 |
| na_ontap_net_port                         | Yes | Yes | 21.14.0 | 9.6 |
| na_ontap_net_routes                       | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_net_subnet                       | Yes | No | | | No REST equivalent |
| na_ontap_net_vlan                         | Yes | Yes | 21.13.0 | 9.6 |
| na_ontap_nfs                              | Yes | Yes | 21.17.0 | 9.6 |
| na_ontap_node                             | Yes | Yes | 21.3.0 | 9.6 |
| na_ontap_ntfs_dacl                        | Yes | | | |
| na_ontap_ntfs_sd                          | Yes | | | |
| na_ontap_ntp                              | Yes | Yes | 21.11.0 | 9.6 |
| na_ontap_nvme                             | Yes | | | |
| na_ontap_nvme_namespace                   | Yes | | | |
| na_ontap_nvme_subsystem                   | Yes | | | |
| na_ontap_object_store                     | Yes | Yes |19.10.0| 9.6 |
| na_ontap_partitions                       | No | Yes | 21.8.0 | 9.6 |
| na_ontap_ports                            | Yes | Yes | 21.16.0 | 9.6 | Adding/removing ports in portset requires ONTAP 9.9 in REST.
| na_ontap_portset                          | Yes | | | |
| na_ontap_publickey                        | No | Yes | 21.7.0 | 9.7 |
| na_ontap_qos_adaptive_policy_group        | Yes | No | | | Deprecated, use netapp.ontap.na_ontap_qos_policy_group.
| na_ontap_qos_policy_group                 | Yes | Yes | 21.19.0 | 9.6 |
| na_ontap_qtree                            | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_quota_policy                     | Yes | | | |
| na_ontap_quotas                           | Yes | | | |
| na_ontap_rest_cli                         | No | Yes | 19.10.0 | 9.6 |
| na_ontap_rest_info                        | No | Yes | 20.5.0 | 9.6 |
| na_ontap_restit                           | No | Yes | 20.4.0 | 9.6 |
| na_ontap_security_certificates            | Yes | Yes | 20.7.0 | 9.6 |
| na_ontap_security_config                  | Yes | Yes | 21.3.0 | 9.6 |
| na_ontap_security_key_manager             | Yes | | | |
| na_ontap_service_policy                   | No | Yes | 21.7.0 | 9.8 |
| na_ontap_service_processor_network        | Yes | | | |
| na_ontap_snaplock_clock                   | Yes | Yes | 21.4.0 | 9.6 |
| na_ontap_snapmirror                       | Yes | Yes | 21.15.0 | 9.6 | create_destination, source_cluster, destination_cluster, require ONTAP 9.7 in REST
| na_ontap_snapmirror_policy                | Yes | Yes | 20.3.0 | 9.6 |
| na_ontap_snapshot                         | Yes | Partial | | 9.6 | Only Some options have rest support |
| na_ontap_snapshot_policy                  | Yes | Yes | 21.18.0 | 9.6 | add, modify and schedule snapshot schedule requires ONTAP 9.8 in REST.
| na_ontap_snmp                             | Yes | Yes | 21.9.0 | 9.6 |
| na_ontap_snmp_traphosts                   | No | Yes | 20.4.0 | 9.6 |
| na_ontap_software_update                  | Yes | | | |
| na_ontap_ssh_command                      | Yes | | | |
| na_ontap_storage_auto_giveback            | Yes | Yes | 21.3.0 | 9.6 |
| na_ontap_storage_failover                 | Yes | Yes  | 21.3.0 | 9.6 |
| na_ontap_svm                              | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_svm_options                      | Yes | | | |
| na_ontap_ucadapter                        | Yes | | | |
| na_ontap_unix_group                       | Yes | | | |
| na_ontap_unix_user                        | Yes | | | |
| na_ontap_user                             | Yes | Yes | 20.6.0 | 9.6 |
| na_ontap_user_role                        | Yes | | | |
| na_ontap_volume                           | Yes | Yes | 21.14.0 | 9.6 | Requires use_rest: always |
| na_ontap_volume_autosize                  | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_volume_clone                     | Yes | Yes | 21.16.0 | 9.6 |
| na_ontap_volume_efficiency                | Yes | Yes  | 21.2.0 | 9.6 |
| na_ontap_volume_snaplock                  | Yes | No | | | na_ontap_volume supports SnapLock options for REST.
| na_ontap_vscan                            | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_vscan_on_access_policy           | Yes | | | |
| na_ontap_vscan_on_demand_task             | Yes | | | |
| na_ontap_vscan_scanner_pool               | Yes | Yes | 19.10.0 | 9.6 |
| na_ontap_vserver_cifs_security            | Yes | | | |
| na_ontap_vserver_peer                     | Yes | Yes | 21.14.0 | 9.6 |
| na_ontap_wait_for_condition               | Yes | | | |
| na_ontap_wwpn_alias                       | No | Yes | 20.4.0 | 9.6 |
| na_ontap_zapit                            | Yes | No | | | ZAPI only.  See na_ontap_restit |

