# msgraph_client.generated.SharesListApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**share_delete_list**](SharesListApi.md#share_delete_list) | **DELETE** /shares/{sharedDriveItem-id}/list | Delete navigation property list for shares
[**share_get_list**](SharesListApi.md#share_get_list) | **GET** /shares/{sharedDriveItem-id}/list | Get list from shares
[**share_list_column_get_count**](SharesListApi.md#share_list_column_get_count) | **GET** /shares/{sharedDriveItem-id}/list/columns/$count | Get the number of the resource
[**share_list_column_get_source_column**](SharesListApi.md#share_list_column_get_source_column) | **GET** /shares/{sharedDriveItem-id}/list/columns/{columnDefinition-id}/sourceColumn | Get sourceColumn from shares
[**share_list_content_type_add_copy**](SharesListApi.md#share_list_content_type_add_copy) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/microsoft.graph.addCopy | Invoke action addCopy
[**share_list_content_type_add_copy_from_content_type_hub**](SharesListApi.md#share_list_content_type_add_copy_from_content_type_hub) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/microsoft.graph.addCopyFromContentTypeHub | Invoke action addCopyFromContentTypeHub
[**share_list_content_type_associate_graph_w_pre_hub_site**](SharesListApi.md#share_list_content_type_associate_graph_w_pre_hub_site) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/microsoft.graph.associateWithHubSites | Invoke action associateWithHubSites
[**share_list_content_type_base_type_get_count**](SharesListApi.md#share_list_content_type_base_type_get_count) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/baseTypes/$count | Get the number of the resource
[**share_list_content_type_column_get_count**](SharesListApi.md#share_list_content_type_column_get_count) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns/$count | Get the number of the resource
[**share_list_content_type_column_get_source_column**](SharesListApi.md#share_list_content_type_column_get_source_column) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id}/sourceColumn | Get sourceColumn from shares
[**share_list_content_type_column_link_get_count**](SharesListApi.md#share_list_content_type_column_link_get_count) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnLinks/$count | Get the number of the resource
[**share_list_content_type_column_position_get_count**](SharesListApi.md#share_list_content_type_column_position_get_count) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnPositions/$count | Get the number of the resource
[**share_list_content_type_copy_to_default_content_location**](SharesListApi.md#share_list_content_type_copy_to_default_content_location) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/microsoft.graph.copyToDefaultContentLocation | Invoke action copyToDefaultContentLocation
[**share_list_content_type_create_column**](SharesListApi.md#share_list_content_type_create_column) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns | Create new navigation property to columns for shares
[**share_list_content_type_create_column_link**](SharesListApi.md#share_list_content_type_create_column_link) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnLinks | Create new navigation property to columnLinks for shares
[**share_list_content_type_delete_column**](SharesListApi.md#share_list_content_type_delete_column) | **DELETE** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id} | Delete navigation property columns for shares
[**share_list_content_type_delete_column_link**](SharesListApi.md#share_list_content_type_delete_column_link) | **DELETE** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnLinks/{columnLink-id} | Delete navigation property columnLinks for shares
[**share_list_content_type_get_base**](SharesListApi.md#share_list_content_type_get_base) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/base | Get base from shares
[**share_list_content_type_get_base_type**](SharesListApi.md#share_list_content_type_get_base_type) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/baseTypes/{contentType-id1} | Get baseTypes from shares
[**share_list_content_type_get_column**](SharesListApi.md#share_list_content_type_get_column) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id} | Get columns from shares
[**share_list_content_type_get_column_link**](SharesListApi.md#share_list_content_type_get_column_link) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnLinks/{columnLink-id} | Get columnLinks from shares
[**share_list_content_type_get_column_position**](SharesListApi.md#share_list_content_type_get_column_position) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnPositions/{columnDefinition-id} | Get columnPositions from shares
[**share_list_content_type_get_compatible_hub_content_type**](SharesListApi.md#share_list_content_type_get_compatible_hub_content_type) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/microsoft.graph.getCompatibleHubContentTypes() | Invoke function getCompatibleHubContentTypes
[**share_list_content_type_get_count**](SharesListApi.md#share_list_content_type_get_count) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/$count | Get the number of the resource
[**share_list_content_type_is_published**](SharesListApi.md#share_list_content_type_is_published) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/microsoft.graph.isPublished() | Invoke function isPublished
[**share_list_content_type_list_base_type**](SharesListApi.md#share_list_content_type_list_base_type) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/baseTypes | Get baseTypes from shares
[**share_list_content_type_list_column**](SharesListApi.md#share_list_content_type_list_column) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns | Get columns from shares
[**share_list_content_type_list_column_link**](SharesListApi.md#share_list_content_type_list_column_link) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnLinks | Get columnLinks from shares
[**share_list_content_type_list_column_position**](SharesListApi.md#share_list_content_type_list_column_position) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnPositions | Get columnPositions from shares
[**share_list_content_type_publish**](SharesListApi.md#share_list_content_type_publish) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/microsoft.graph.publish | Invoke action publish
[**share_list_content_type_unpublish**](SharesListApi.md#share_list_content_type_unpublish) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/microsoft.graph.unpublish | Invoke action unpublish
[**share_list_content_type_update_column**](SharesListApi.md#share_list_content_type_update_column) | **PATCH** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id} | Update the navigation property columns in shares
[**share_list_content_type_update_column_link**](SharesListApi.md#share_list_content_type_update_column_link) | **PATCH** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id}/columnLinks/{columnLink-id} | Update the navigation property columnLinks in shares
[**share_list_create_column**](SharesListApi.md#share_list_create_column) | **POST** /shares/{sharedDriveItem-id}/list/columns | Create new navigation property to columns for shares
[**share_list_create_content_type**](SharesListApi.md#share_list_create_content_type) | **POST** /shares/{sharedDriveItem-id}/list/contentTypes | Create new navigation property to contentTypes for shares
[**share_list_create_item**](SharesListApi.md#share_list_create_item) | **POST** /shares/{sharedDriveItem-id}/list/items | Create new navigation property to items for shares
[**share_list_create_operation**](SharesListApi.md#share_list_create_operation) | **POST** /shares/{sharedDriveItem-id}/list/operations | Create new navigation property to operations for shares
[**share_list_create_subscription**](SharesListApi.md#share_list_create_subscription) | **POST** /shares/{sharedDriveItem-id}/list/subscriptions | Create new navigation property to subscriptions for shares
[**share_list_created_graph_b_pre_user_get_mailbox_setting**](SharesListApi.md#share_list_created_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/list/createdByUser/mailboxSettings | Get mailboxSettings property value
[**share_list_created_graph_b_pre_user_list_service_provisioning_error**](SharesListApi.md#share_list_created_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/list/createdByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_list_created_graph_b_pre_user_service_provisioning_error_get_count**](SharesListApi.md#share_list_created_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/list/createdByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_list_created_graph_b_pre_user_update_mailbox_setting**](SharesListApi.md#share_list_created_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/list/createdByUser/mailboxSettings | Update property mailboxSettings value.
[**share_list_delete_column**](SharesListApi.md#share_list_delete_column) | **DELETE** /shares/{sharedDriveItem-id}/list/columns/{columnDefinition-id} | Delete navigation property columns for shares
[**share_list_delete_content_type**](SharesListApi.md#share_list_delete_content_type) | **DELETE** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id} | Delete navigation property contentTypes for shares
[**share_list_delete_item**](SharesListApi.md#share_list_delete_item) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id} | Delete navigation property items for shares
[**share_list_delete_operation**](SharesListApi.md#share_list_delete_operation) | **DELETE** /shares/{sharedDriveItem-id}/list/operations/{richLongRunningOperation-id} | Delete navigation property operations for shares
[**share_list_delete_subscription**](SharesListApi.md#share_list_delete_subscription) | **DELETE** /shares/{sharedDriveItem-id}/list/subscriptions/{subscription-id} | Delete navigation property subscriptions for shares
[**share_list_get_column**](SharesListApi.md#share_list_get_column) | **GET** /shares/{sharedDriveItem-id}/list/columns/{columnDefinition-id} | Get columns from shares
[**share_list_get_content_type**](SharesListApi.md#share_list_get_content_type) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id} | Get contentTypes from shares
[**share_list_get_created_graph_b_pre_user**](SharesListApi.md#share_list_get_created_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/list/createdByUser | Get createdByUser from shares
[**share_list_get_drive**](SharesListApi.md#share_list_get_drive) | **GET** /shares/{sharedDriveItem-id}/list/drive | Get drive from shares
[**share_list_get_item**](SharesListApi.md#share_list_get_item) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id} | Get items from shares
[**share_list_get_last_modified_graph_b_pre_user**](SharesListApi.md#share_list_get_last_modified_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/list/lastModifiedByUser | Get lastModifiedByUser from shares
[**share_list_get_operation**](SharesListApi.md#share_list_get_operation) | **GET** /shares/{sharedDriveItem-id}/list/operations/{richLongRunningOperation-id} | Get operations from shares
[**share_list_get_subscription**](SharesListApi.md#share_list_get_subscription) | **GET** /shares/{sharedDriveItem-id}/list/subscriptions/{subscription-id} | Get subscriptions from shares
[**share_list_item_create_document_set_version**](SharesListApi.md#share_list_item_create_document_set_version) | **POST** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions | Create new navigation property to documentSetVersions for shares
[**share_list_item_create_link**](SharesListApi.md#share_list_item_create_link) | **POST** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/microsoft.graph.createLink | Invoke action createLink
[**share_list_item_create_version**](SharesListApi.md#share_list_item_create_version) | **POST** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions | Create new navigation property to versions for shares
[**share_list_item_created_graph_b_pre_user_get_mailbox_setting**](SharesListApi.md#share_list_item_created_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/createdByUser/mailboxSettings | Get mailboxSettings property value
[**share_list_item_created_graph_b_pre_user_list_service_provisioning_error**](SharesListApi.md#share_list_item_created_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/createdByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count**](SharesListApi.md#share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/createdByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_list_item_created_graph_b_pre_user_update_mailbox_setting**](SharesListApi.md#share_list_item_created_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/createdByUser/mailboxSettings | Update property mailboxSettings value.
[**share_list_item_delete_document_set_version**](SharesListApi.md#share_list_item_delete_document_set_version) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id} | Delete navigation property documentSetVersions for shares
[**share_list_item_delete_drive_item_content**](SharesListApi.md#share_list_item_delete_drive_item_content) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/driveItem/content | Delete content for the navigation property driveItem in shares
[**share_list_item_delete_field**](SharesListApi.md#share_list_item_delete_field) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/fields | Delete navigation property fields for shares
[**share_list_item_delete_version**](SharesListApi.md#share_list_item_delete_version) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id} | Delete navigation property versions for shares
[**share_list_item_delta1**](SharesListApi.md#share_list_item_delta1) | **GET** /shares/{sharedDriveItem-id}/list/items/microsoft.graph.delta() | Invoke function delta
[**share_list_item_delta2**](SharesListApi.md#share_list_item_delta2) | **GET** /shares/{sharedDriveItem-id}/list/items/microsoft.graph.delta(token&#x3D;&#39;{token}&#39;) | Invoke function delta
[**share_list_item_document_set_version_delete_field**](SharesListApi.md#share_list_item_document_set_version_delete_field) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/fields | Delete navigation property fields for shares
[**share_list_item_document_set_version_get_count**](SharesListApi.md#share_list_item_document_set_version_get_count) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/$count | Get the number of the resource
[**share_list_item_document_set_version_get_field**](SharesListApi.md#share_list_item_document_set_version_get_field) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/fields | Get fields from shares
[**share_list_item_document_set_version_restore**](SharesListApi.md#share_list_item_document_set_version_restore) | **POST** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/microsoft.graph.restore | Invoke action restore
[**share_list_item_document_set_version_update_field**](SharesListApi.md#share_list_item_document_set_version_update_field) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/fields | Update the navigation property fields in shares
[**share_list_item_get_activities_graph_b_pre_interval1**](SharesListApi.md#share_list_item_get_activities_graph_b_pre_interval1) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/microsoft.graph.getActivitiesByInterval() | Invoke function getActivitiesByInterval
[**share_list_item_get_activities_graph_b_pre_interval2**](SharesListApi.md#share_list_item_get_activities_graph_b_pre_interval2) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/microsoft.graph.getActivitiesByInterval(startDateTime&#x3D;&#39;{startDateTime}&#39;,endDateTime&#x3D;&#39;{endDateTime}&#39;,interval&#x3D;&#39;{interval}&#39;) | Invoke function getActivitiesByInterval
[**share_list_item_get_analytic**](SharesListApi.md#share_list_item_get_analytic) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/analytics | Get analytics from shares
[**share_list_item_get_created_graph_b_pre_user**](SharesListApi.md#share_list_item_get_created_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/createdByUser | Get createdByUser from shares
[**share_list_item_get_document_set_version**](SharesListApi.md#share_list_item_get_document_set_version) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id} | Get documentSetVersions from shares
[**share_list_item_get_drive_item**](SharesListApi.md#share_list_item_get_drive_item) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/driveItem | Get driveItem from shares
[**share_list_item_get_drive_item_content**](SharesListApi.md#share_list_item_get_drive_item_content) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/driveItem/content | Get content for the navigation property driveItem from shares
[**share_list_item_get_field**](SharesListApi.md#share_list_item_get_field) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/fields | Get fields from shares
[**share_list_item_get_last_modified_graph_b_pre_user**](SharesListApi.md#share_list_item_get_last_modified_graph_b_pre_user) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/lastModifiedByUser | Get lastModifiedByUser from shares
[**share_list_item_get_version**](SharesListApi.md#share_list_item_get_version) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id} | Get versions from shares
[**share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting**](SharesListApi.md#share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/lastModifiedByUser/mailboxSettings | Get mailboxSettings property value
[**share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error**](SharesListApi.md#share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/lastModifiedByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count**](SharesListApi.md#share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/lastModifiedByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting**](SharesListApi.md#share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/lastModifiedByUser/mailboxSettings | Update property mailboxSettings value.
[**share_list_item_list_document_set_version**](SharesListApi.md#share_list_item_list_document_set_version) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions | Get documentSetVersions from shares
[**share_list_item_list_version**](SharesListApi.md#share_list_item_list_version) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions | Get versions from shares
[**share_list_item_set_drive_item_content**](SharesListApi.md#share_list_item_set_drive_item_content) | **PUT** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/driveItem/content | Update content for the navigation property driveItem in shares
[**share_list_item_update_document_set_version**](SharesListApi.md#share_list_item_update_document_set_version) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id} | Update the navigation property documentSetVersions in shares
[**share_list_item_update_field**](SharesListApi.md#share_list_item_update_field) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/fields | Update the navigation property fields in shares
[**share_list_item_update_version**](SharesListApi.md#share_list_item_update_version) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id} | Update the navigation property versions in shares
[**share_list_item_version_delete_field**](SharesListApi.md#share_list_item_version_delete_field) | **DELETE** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/fields | Delete navigation property fields for shares
[**share_list_item_version_get_count**](SharesListApi.md#share_list_item_version_get_count) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/$count | Get the number of the resource
[**share_list_item_version_get_field**](SharesListApi.md#share_list_item_version_get_field) | **GET** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/fields | Get fields from shares
[**share_list_item_version_restore_version**](SharesListApi.md#share_list_item_version_restore_version) | **POST** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/microsoft.graph.restoreVersion | Invoke action restoreVersion
[**share_list_item_version_update_field**](SharesListApi.md#share_list_item_version_update_field) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/fields | Update the navigation property fields in shares
[**share_list_last_modified_graph_b_pre_user_get_mailbox_setting**](SharesListApi.md#share_list_last_modified_graph_b_pre_user_get_mailbox_setting) | **GET** /shares/{sharedDriveItem-id}/list/lastModifiedByUser/mailboxSettings | Get mailboxSettings property value
[**share_list_last_modified_graph_b_pre_user_list_service_provisioning_error**](SharesListApi.md#share_list_last_modified_graph_b_pre_user_list_service_provisioning_error) | **GET** /shares/{sharedDriveItem-id}/list/lastModifiedByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count**](SharesListApi.md#share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /shares/{sharedDriveItem-id}/list/lastModifiedByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**share_list_last_modified_graph_b_pre_user_update_mailbox_setting**](SharesListApi.md#share_list_last_modified_graph_b_pre_user_update_mailbox_setting) | **PATCH** /shares/{sharedDriveItem-id}/list/lastModifiedByUser/mailboxSettings | Update property mailboxSettings value.
[**share_list_list_column**](SharesListApi.md#share_list_list_column) | **GET** /shares/{sharedDriveItem-id}/list/columns | Get columns from shares
[**share_list_list_content_type**](SharesListApi.md#share_list_list_content_type) | **GET** /shares/{sharedDriveItem-id}/list/contentTypes | Get contentTypes from shares
[**share_list_list_item**](SharesListApi.md#share_list_list_item) | **GET** /shares/{sharedDriveItem-id}/list/items | Get items from shares
[**share_list_list_operation**](SharesListApi.md#share_list_list_operation) | **GET** /shares/{sharedDriveItem-id}/list/operations | Get operations from shares
[**share_list_list_subscription**](SharesListApi.md#share_list_list_subscription) | **GET** /shares/{sharedDriveItem-id}/list/subscriptions | Get subscriptions from shares
[**share_list_operation_get_count**](SharesListApi.md#share_list_operation_get_count) | **GET** /shares/{sharedDriveItem-id}/list/operations/$count | Get the number of the resource
[**share_list_subscription_get_count**](SharesListApi.md#share_list_subscription_get_count) | **GET** /shares/{sharedDriveItem-id}/list/subscriptions/$count | Get the number of the resource
[**share_list_subscription_reauthorize**](SharesListApi.md#share_list_subscription_reauthorize) | **POST** /shares/{sharedDriveItem-id}/list/subscriptions/{subscription-id}/microsoft.graph.reauthorize | Invoke action reauthorize
[**share_list_update_column**](SharesListApi.md#share_list_update_column) | **PATCH** /shares/{sharedDriveItem-id}/list/columns/{columnDefinition-id} | Update the navigation property columns in shares
[**share_list_update_content_type**](SharesListApi.md#share_list_update_content_type) | **PATCH** /shares/{sharedDriveItem-id}/list/contentTypes/{contentType-id} | Update the navigation property contentTypes in shares
[**share_list_update_item**](SharesListApi.md#share_list_update_item) | **PATCH** /shares/{sharedDriveItem-id}/list/items/{listItem-id} | Update the navigation property items in shares
[**share_list_update_operation**](SharesListApi.md#share_list_update_operation) | **PATCH** /shares/{sharedDriveItem-id}/list/operations/{richLongRunningOperation-id} | Update the navigation property operations in shares
[**share_list_update_subscription**](SharesListApi.md#share_list_update_subscription) | **PATCH** /shares/{sharedDriveItem-id}/list/subscriptions/{subscription-id} | Update the navigation property subscriptions in shares
[**share_update_list**](SharesListApi.md#share_update_list) | **PATCH** /shares/{sharedDriveItem-id}/list | Update the navigation property list in shares


# **share_delete_list**
> share_delete_list(shared_drive_item_id, if_match=if_match)

Delete navigation property list for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property list for shares
        api_instance.share_delete_list(shared_drive_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_delete_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_get_list**
> MicrosoftGraphList share_get_list(shared_drive_item_id, select=select, expand=expand)

Get list from shares

Used to access the underlying list

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list import MicrosoftGraphList
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get list from shares
        api_response = api_instance.share_get_list(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_get_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_get_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphList**](MicrosoftGraphList.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_column_get_count**
> int share_list_column_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_column_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_column_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_column_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_column_get_source_column**
> MicrosoftGraphColumnDefinition share_list_column_get_source_column(shared_drive_item_id, column_definition_id, select=select, expand=expand)

Get sourceColumn from shares

The source column for the content type column.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get sourceColumn from shares
        api_response = api_instance.share_list_column_get_source_column(shared_drive_item_id, column_definition_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_column_get_source_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_column_get_source_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_add_copy**
> MicrosoftGraphContentType share_list_content_type_add_copy(shared_drive_item_id, drive_list_content_type_add_copy_request)

Invoke action addCopy

Add a copy of a content type from a site to a list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_list_content_type_add_copy_request import DriveListContentTypeAddCopyRequest
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_list_content_type_add_copy_request = msgraph_client.generated.DriveListContentTypeAddCopyRequest() # DriveListContentTypeAddCopyRequest | Action parameters

    try:
        # Invoke action addCopy
        api_response = api_instance.share_list_content_type_add_copy(shared_drive_item_id, drive_list_content_type_add_copy_request)
        print("The response of SharesListApi->share_list_content_type_add_copy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_add_copy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_list_content_type_add_copy_request** | [**DriveListContentTypeAddCopyRequest**](DriveListContentTypeAddCopyRequest.md)| Action parameters | 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_add_copy_from_content_type_hub**
> MicrosoftGraphContentType share_list_content_type_add_copy_from_content_type_hub(shared_drive_item_id, drive_list_content_type_add_copy_from_content_type_hub_request)

Invoke action addCopyFromContentTypeHub

Add or sync a copy of a published content type from the content type hub to a target site or a list. This method is part of the content type publishing changes to optimize the syncing of published content types to sites and lists, effectively switching from a 'push everywhere' to 'pull as needed' approach. The method allows users to pull content types directly from the content type hub to a site or list. For more information, see contentType: getCompatibleHubContentTypes and the blog post Syntex Product Updates – August 2021.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_list_content_type_add_copy_from_content_type_hub_request import DriveListContentTypeAddCopyFromContentTypeHubRequest
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    drive_list_content_type_add_copy_from_content_type_hub_request = msgraph_client.generated.DriveListContentTypeAddCopyFromContentTypeHubRequest() # DriveListContentTypeAddCopyFromContentTypeHubRequest | Action parameters

    try:
        # Invoke action addCopyFromContentTypeHub
        api_response = api_instance.share_list_content_type_add_copy_from_content_type_hub(shared_drive_item_id, drive_list_content_type_add_copy_from_content_type_hub_request)
        print("The response of SharesListApi->share_list_content_type_add_copy_from_content_type_hub:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_add_copy_from_content_type_hub: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **drive_list_content_type_add_copy_from_content_type_hub_request** | [**DriveListContentTypeAddCopyFromContentTypeHubRequest**](DriveListContentTypeAddCopyFromContentTypeHubRequest.md)| Action parameters | 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_associate_graph_w_pre_hub_site**
> share_list_content_type_associate_graph_w_pre_hub_site(shared_drive_item_id, content_type_id, drive_list_content_type_associate_graph_w_pre_hub_site_request)

Invoke action associateWithHubSites

Associate a published content type present in a content type hub with a list of hub sites.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_list_content_type_associate_graph_w_pre_hub_site_request import DriveListContentTypeAssociateGraphWPreHubSiteRequest
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    drive_list_content_type_associate_graph_w_pre_hub_site_request = msgraph_client.generated.DriveListContentTypeAssociateGraphWPreHubSiteRequest() # DriveListContentTypeAssociateGraphWPreHubSiteRequest | Action parameters

    try:
        # Invoke action associateWithHubSites
        api_instance.share_list_content_type_associate_graph_w_pre_hub_site(shared_drive_item_id, content_type_id, drive_list_content_type_associate_graph_w_pre_hub_site_request)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_associate_graph_w_pre_hub_site: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **drive_list_content_type_associate_graph_w_pre_hub_site_request** | [**DriveListContentTypeAssociateGraphWPreHubSiteRequest**](DriveListContentTypeAssociateGraphWPreHubSiteRequest.md)| Action parameters | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_base_type_get_count**
> int share_list_content_type_base_type_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_content_type_base_type_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_content_type_base_type_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_base_type_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_column_get_count**
> int share_list_content_type_column_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_content_type_column_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_content_type_column_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_column_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_column_get_source_column**
> MicrosoftGraphColumnDefinition share_list_content_type_column_get_source_column(shared_drive_item_id, content_type_id, column_definition_id, select=select, expand=expand)

Get sourceColumn from shares

The source column for the content type column.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get sourceColumn from shares
        api_response = api_instance.share_list_content_type_column_get_source_column(shared_drive_item_id, content_type_id, column_definition_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_column_get_source_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_column_get_source_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_column_link_get_count**
> int share_list_content_type_column_link_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_content_type_column_link_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_content_type_column_link_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_column_link_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_column_position_get_count**
> int share_list_content_type_column_position_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_content_type_column_position_get_count(shared_drive_item_id, content_type_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_content_type_column_position_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_column_position_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_copy_to_default_content_location**
> share_list_content_type_copy_to_default_content_location(shared_drive_item_id, content_type_id, drive_list_content_type_copy_to_default_content_location_request)

Invoke action copyToDefaultContentLocation

Copy a file to a default content location in a content type. The file can then be added as a default file or template via a POST operation.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_list_content_type_copy_to_default_content_location_request import DriveListContentTypeCopyToDefaultContentLocationRequest
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    drive_list_content_type_copy_to_default_content_location_request = msgraph_client.generated.DriveListContentTypeCopyToDefaultContentLocationRequest() # DriveListContentTypeCopyToDefaultContentLocationRequest | Action parameters

    try:
        # Invoke action copyToDefaultContentLocation
        api_instance.share_list_content_type_copy_to_default_content_location(shared_drive_item_id, content_type_id, drive_list_content_type_copy_to_default_content_location_request)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_copy_to_default_content_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **drive_list_content_type_copy_to_default_content_location_request** | [**DriveListContentTypeCopyToDefaultContentLocationRequest**](DriveListContentTypeCopyToDefaultContentLocationRequest.md)| Action parameters | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_create_column**
> MicrosoftGraphColumnDefinition share_list_content_type_create_column(shared_drive_item_id, content_type_id, microsoft_graph_column_definition)

Create new navigation property to columns for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property

    try:
        # Create new navigation property to columns for shares
        api_response = api_instance.share_list_content_type_create_column(shared_drive_item_id, content_type_id, microsoft_graph_column_definition)
        print("The response of SharesListApi->share_list_content_type_create_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_create_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **microsoft_graph_column_definition** | [**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)| New navigation property | 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_create_column_link**
> MicrosoftGraphColumnLink share_list_content_type_create_column_link(shared_drive_item_id, content_type_id, microsoft_graph_column_link)

Create new navigation property to columnLinks for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_link import MicrosoftGraphColumnLink
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    microsoft_graph_column_link = msgraph_client.generated.MicrosoftGraphColumnLink() # MicrosoftGraphColumnLink | New navigation property

    try:
        # Create new navigation property to columnLinks for shares
        api_response = api_instance.share_list_content_type_create_column_link(shared_drive_item_id, content_type_id, microsoft_graph_column_link)
        print("The response of SharesListApi->share_list_content_type_create_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_create_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **microsoft_graph_column_link** | [**MicrosoftGraphColumnLink**](MicrosoftGraphColumnLink.md)| New navigation property | 

### Return type

[**MicrosoftGraphColumnLink**](MicrosoftGraphColumnLink.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_delete_column**
> share_list_content_type_delete_column(shared_drive_item_id, content_type_id, column_definition_id, if_match=if_match)

Delete navigation property columns for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property columns for shares
        api_instance.share_list_content_type_delete_column(shared_drive_item_id, content_type_id, column_definition_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_delete_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_delete_column_link**
> share_list_content_type_delete_column_link(shared_drive_item_id, content_type_id, column_link_id, if_match=if_match)

Delete navigation property columnLinks for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_link_id = 'column_link_id_example' # str | The unique identifier of columnLink
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property columnLinks for shares
        api_instance.share_list_content_type_delete_column_link(shared_drive_item_id, content_type_id, column_link_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_delete_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_link_id** | **str**| The unique identifier of columnLink | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_base**
> MicrosoftGraphContentType share_list_content_type_get_base(shared_drive_item_id, content_type_id, select=select, expand=expand)

Get base from shares

Parent contentType from which this content type is derived.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get base from shares
        api_response = api_instance.share_list_content_type_get_base(shared_drive_item_id, content_type_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_get_base:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_base: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_base_type**
> MicrosoftGraphContentType share_list_content_type_get_base_type(shared_drive_item_id, content_type_id, content_type_id1, select=select, expand=expand)

Get baseTypes from shares

The collection of content types that are ancestors of this content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    content_type_id1 = 'content_type_id1_example' # str | The unique identifier of contentType
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get baseTypes from shares
        api_response = api_instance.share_list_content_type_get_base_type(shared_drive_item_id, content_type_id, content_type_id1, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_get_base_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_base_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **content_type_id1** | **str**| The unique identifier of contentType | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_column**
> MicrosoftGraphColumnDefinition share_list_content_type_get_column(shared_drive_item_id, content_type_id, column_definition_id, select=select, expand=expand)

Get columns from shares

The collection of column definitions for this content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from shares
        api_response = api_instance.share_list_content_type_get_column(shared_drive_item_id, content_type_id, column_definition_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_get_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_column_link**
> MicrosoftGraphColumnLink share_list_content_type_get_column_link(shared_drive_item_id, content_type_id, column_link_id, select=select, expand=expand)

Get columnLinks from shares

The collection of columns that are required by this content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_link import MicrosoftGraphColumnLink
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_link_id = 'column_link_id_example' # str | The unique identifier of columnLink
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columnLinks from shares
        api_response = api_instance.share_list_content_type_get_column_link(shared_drive_item_id, content_type_id, column_link_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_get_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_link_id** | **str**| The unique identifier of columnLink | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnLink**](MicrosoftGraphColumnLink.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_column_position**
> MicrosoftGraphColumnDefinition share_list_content_type_get_column_position(shared_drive_item_id, content_type_id, column_definition_id, select=select, expand=expand)

Get columnPositions from shares

Column order information in a content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columnPositions from shares
        api_response = api_instance.share_list_content_type_get_column_position(shared_drive_item_id, content_type_id, column_definition_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_get_column_position:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_column_position: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_compatible_hub_content_type**
> CollectionOfContentType share_list_content_type_get_compatible_hub_content_type(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function getCompatibleHubContentTypes

Get a list of compatible content types from the content type hub that can be added to a target site or a list. This method is part of the content type publishing changes to optimize the syncing of published content types to sites and lists, effectively switching from a 'push everywhere' to 'pull as needed' approach. The method allows users to pull content types directly from the content type hub to a site or list. For more information, see contentType: addCopyFromContentTypeHub and the blog post Syntex Product Updates – August 2021.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_content_type import CollectionOfContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function getCompatibleHubContentTypes
        api_response = api_instance.share_list_content_type_get_compatible_hub_content_type(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListApi->share_list_content_type_get_compatible_hub_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_compatible_hub_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfContentType**](CollectionOfContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_get_count**
> int share_list_content_type_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_content_type_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_content_type_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_is_published**
> DriveListContentTypeIsPublished2XXResponse share_list_content_type_is_published(shared_drive_item_id, content_type_id)

Invoke function isPublished

Check the publishing status of a contentType in a content type hub site.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_list_content_type_is_published2_xx_response import DriveListContentTypeIsPublished2XXResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType

    try:
        # Invoke function isPublished
        api_response = api_instance.share_list_content_type_is_published(shared_drive_item_id, content_type_id)
        print("The response of SharesListApi->share_list_content_type_is_published:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_is_published: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 

### Return type

[**DriveListContentTypeIsPublished2XXResponse**](DriveListContentTypeIsPublished2XXResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_list_base_type**
> MicrosoftGraphContentTypeCollectionResponse share_list_content_type_list_base_type(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get baseTypes from shares

The collection of content types that are ancestors of this content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type_collection_response import MicrosoftGraphContentTypeCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get baseTypes from shares
        api_response = api_instance.share_list_content_type_list_base_type(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_list_base_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_list_base_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphContentTypeCollectionResponse**](MicrosoftGraphContentTypeCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_list_column**
> MicrosoftGraphColumnDefinitionCollectionResponse share_list_content_type_list_column(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columns from shares

The collection of column definitions for this content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition_collection_response import MicrosoftGraphColumnDefinitionCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from shares
        api_response = api_instance.share_list_content_type_list_column(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_list_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_list_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinitionCollectionResponse**](MicrosoftGraphColumnDefinitionCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_list_column_link**
> MicrosoftGraphColumnLinkCollectionResponse share_list_content_type_list_column_link(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columnLinks from shares

The collection of columns that are required by this content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_link_collection_response import MicrosoftGraphColumnLinkCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columnLinks from shares
        api_response = api_instance.share_list_content_type_list_column_link(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_list_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_list_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnLinkCollectionResponse**](MicrosoftGraphColumnLinkCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_list_column_position**
> MicrosoftGraphColumnDefinitionCollectionResponse share_list_content_type_list_column_position(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columnPositions from shares

Column order information in a content type.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition_collection_response import MicrosoftGraphColumnDefinitionCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columnPositions from shares
        api_response = api_instance.share_list_content_type_list_column_position(shared_drive_item_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_content_type_list_column_position:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_list_column_position: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinitionCollectionResponse**](MicrosoftGraphColumnDefinitionCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_publish**
> share_list_content_type_publish(shared_drive_item_id, content_type_id)

Invoke action publish

Publishes a contentType present in the content type hub site.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType

    try:
        # Invoke action publish
        api_instance.share_list_content_type_publish(shared_drive_item_id, content_type_id)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_publish: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_unpublish**
> share_list_content_type_unpublish(shared_drive_item_id, content_type_id)

Invoke action unpublish

Unpublish a contentType from a content type hub site.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType

    try:
        # Invoke action unpublish
        api_instance.share_list_content_type_unpublish(shared_drive_item_id, content_type_id)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_unpublish: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_update_column**
> MicrosoftGraphColumnDefinition share_list_content_type_update_column(shared_drive_item_id, content_type_id, column_definition_id, microsoft_graph_column_definition)

Update the navigation property columns in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property values

    try:
        # Update the navigation property columns in shares
        api_response = api_instance.share_list_content_type_update_column(shared_drive_item_id, content_type_id, column_definition_id, microsoft_graph_column_definition)
        print("The response of SharesListApi->share_list_content_type_update_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_update_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **microsoft_graph_column_definition** | [**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)| New navigation property values | 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_content_type_update_column_link**
> MicrosoftGraphColumnLink share_list_content_type_update_column_link(shared_drive_item_id, content_type_id, column_link_id, microsoft_graph_column_link)

Update the navigation property columnLinks in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_link import MicrosoftGraphColumnLink
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_link_id = 'column_link_id_example' # str | The unique identifier of columnLink
    microsoft_graph_column_link = msgraph_client.generated.MicrosoftGraphColumnLink() # MicrosoftGraphColumnLink | New navigation property values

    try:
        # Update the navigation property columnLinks in shares
        api_response = api_instance.share_list_content_type_update_column_link(shared_drive_item_id, content_type_id, column_link_id, microsoft_graph_column_link)
        print("The response of SharesListApi->share_list_content_type_update_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_content_type_update_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **column_link_id** | **str**| The unique identifier of columnLink | 
 **microsoft_graph_column_link** | [**MicrosoftGraphColumnLink**](MicrosoftGraphColumnLink.md)| New navigation property values | 

### Return type

[**MicrosoftGraphColumnLink**](MicrosoftGraphColumnLink.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_create_column**
> MicrosoftGraphColumnDefinition share_list_create_column(shared_drive_item_id, microsoft_graph_column_definition)

Create new navigation property to columns for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property

    try:
        # Create new navigation property to columns for shares
        api_response = api_instance.share_list_create_column(shared_drive_item_id, microsoft_graph_column_definition)
        print("The response of SharesListApi->share_list_create_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_create_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_column_definition** | [**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)| New navigation property | 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_create_content_type**
> MicrosoftGraphContentType share_list_create_content_type(shared_drive_item_id, microsoft_graph_content_type)

Create new navigation property to contentTypes for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_content_type = msgraph_client.generated.MicrosoftGraphContentType() # MicrosoftGraphContentType | New navigation property

    try:
        # Create new navigation property to contentTypes for shares
        api_response = api_instance.share_list_create_content_type(shared_drive_item_id, microsoft_graph_content_type)
        print("The response of SharesListApi->share_list_create_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_create_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_content_type** | [**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)| New navigation property | 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_create_item**
> MicrosoftGraphListItem share_list_create_item(shared_drive_item_id, microsoft_graph_list_item)

Create new navigation property to items for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item import MicrosoftGraphListItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_list_item = msgraph_client.generated.MicrosoftGraphListItem() # MicrosoftGraphListItem | New navigation property

    try:
        # Create new navigation property to items for shares
        api_response = api_instance.share_list_create_item(shared_drive_item_id, microsoft_graph_list_item)
        print("The response of SharesListApi->share_list_create_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_create_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_list_item** | [**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)| New navigation property | 

### Return type

[**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_create_operation**
> MicrosoftGraphRichLongRunningOperation share_list_create_operation(shared_drive_item_id, microsoft_graph_rich_long_running_operation)

Create new navigation property to operations for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_rich_long_running_operation import MicrosoftGraphRichLongRunningOperation
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_rich_long_running_operation = msgraph_client.generated.MicrosoftGraphRichLongRunningOperation() # MicrosoftGraphRichLongRunningOperation | New navigation property

    try:
        # Create new navigation property to operations for shares
        api_response = api_instance.share_list_create_operation(shared_drive_item_id, microsoft_graph_rich_long_running_operation)
        print("The response of SharesListApi->share_list_create_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_create_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_rich_long_running_operation** | [**MicrosoftGraphRichLongRunningOperation**](MicrosoftGraphRichLongRunningOperation.md)| New navigation property | 

### Return type

[**MicrosoftGraphRichLongRunningOperation**](MicrosoftGraphRichLongRunningOperation.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_create_subscription**
> MicrosoftGraphSubscription share_list_create_subscription(shared_drive_item_id, microsoft_graph_subscription)

Create new navigation property to subscriptions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_subscription import MicrosoftGraphSubscription
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_subscription = msgraph_client.generated.MicrosoftGraphSubscription() # MicrosoftGraphSubscription | New navigation property

    try:
        # Create new navigation property to subscriptions for shares
        api_response = api_instance.share_list_create_subscription(shared_drive_item_id, microsoft_graph_subscription)
        print("The response of SharesListApi->share_list_create_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_create_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_subscription** | [**MicrosoftGraphSubscription**](MicrosoftGraphSubscription.md)| New navigation property | 

### Return type

[**MicrosoftGraphSubscription**](MicrosoftGraphSubscription.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_created_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)

Get mailboxSettings property value

Settings for the primary mailbox of the signed-in user. You can get or update settings for sending automatic replies to incoming messages, locale, and time zone. Returned only on $select.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_list_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_created_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_created_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Entity result. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_created_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_list_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get serviceProvisioningErrors property value

Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.  Supports $filter (eq, not, for isResolved and serviceInstance).

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error_collection_response import MicrosoftGraphServiceProvisioningErrorCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get serviceProvisioningErrors property value
        api_response = api_instance.share_list_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_created_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_created_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphServiceProvisioningErrorCollectionResponse**](MicrosoftGraphServiceProvisioningErrorCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_created_graph_b_pre_user_service_provisioning_error_get_count**
> int share_list_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_created_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_created_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_created_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)

Update property mailboxSettings value.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_list_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesListApi->share_list_created_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_created_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_mailbox_settings** | [**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)| New property values | 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_delete_column**
> share_list_delete_column(shared_drive_item_id, column_definition_id, if_match=if_match)

Delete navigation property columns for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property columns for shares
        api_instance.share_list_delete_column(shared_drive_item_id, column_definition_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_delete_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_delete_content_type**
> share_list_delete_content_type(shared_drive_item_id, content_type_id, if_match=if_match)

Delete navigation property contentTypes for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property contentTypes for shares
        api_instance.share_list_delete_content_type(shared_drive_item_id, content_type_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_delete_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_delete_item**
> share_list_delete_item(shared_drive_item_id, list_item_id, if_match=if_match)

Delete navigation property items for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property items for shares
        api_instance.share_list_delete_item(shared_drive_item_id, list_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_delete_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_delete_operation**
> share_list_delete_operation(shared_drive_item_id, rich_long_running_operation_id, if_match=if_match)

Delete navigation property operations for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    rich_long_running_operation_id = 'rich_long_running_operation_id_example' # str | The unique identifier of richLongRunningOperation
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property operations for shares
        api_instance.share_list_delete_operation(shared_drive_item_id, rich_long_running_operation_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_delete_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **rich_long_running_operation_id** | **str**| The unique identifier of richLongRunningOperation | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_delete_subscription**
> share_list_delete_subscription(shared_drive_item_id, subscription_id, if_match=if_match)

Delete navigation property subscriptions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property subscriptions for shares
        api_instance.share_list_delete_subscription(shared_drive_item_id, subscription_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_delete_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **subscription_id** | **str**| The unique identifier of subscription | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_column**
> MicrosoftGraphColumnDefinition share_list_get_column(shared_drive_item_id, column_definition_id, select=select, expand=expand)

Get columns from shares

The collection of field definitions for this list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from shares
        api_response = api_instance.share_list_get_column(shared_drive_item_id, column_definition_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_content_type**
> MicrosoftGraphContentType share_list_get_content_type(shared_drive_item_id, content_type_id, select=select, expand=expand)

Get contentTypes from shares

The collection of content types present in this list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get contentTypes from shares
        api_response = api_instance.share_list_get_content_type(shared_drive_item_id, content_type_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_created_graph_b_pre_user**
> MicrosoftGraphUser share_list_get_created_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)

Get createdByUser from shares

Identity of the user who created the item. Read-only.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_user import MicrosoftGraphUser
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get createdByUser from shares
        api_response = api_instance.share_list_get_created_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_created_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_created_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphUser**](MicrosoftGraphUser.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_drive**
> MicrosoftGraphDrive share_list_get_drive(shared_drive_item_id, select=select, expand=expand)

Get drive from shares

Allows access to the list as a drive resource with driveItems. Only present on document libraries.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive import MicrosoftGraphDrive
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get drive from shares
        api_response = api_instance.share_list_get_drive(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_drive:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDrive**](MicrosoftGraphDrive.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_item**
> MicrosoftGraphListItem share_list_get_item(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get items from shares

All items contained in the list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item import MicrosoftGraphListItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get items from shares
        api_response = api_instance.share_list_get_item(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_last_modified_graph_b_pre_user**
> MicrosoftGraphUser share_list_get_last_modified_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)

Get lastModifiedByUser from shares

Identity of the user who last modified the item. Read-only.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_user import MicrosoftGraphUser
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get lastModifiedByUser from shares
        api_response = api_instance.share_list_get_last_modified_graph_b_pre_user(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_last_modified_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_last_modified_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphUser**](MicrosoftGraphUser.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_operation**
> MicrosoftGraphRichLongRunningOperation share_list_get_operation(shared_drive_item_id, rich_long_running_operation_id, select=select, expand=expand)

Get operations from shares

The collection of long-running operations on the list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_rich_long_running_operation import MicrosoftGraphRichLongRunningOperation
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    rich_long_running_operation_id = 'rich_long_running_operation_id_example' # str | The unique identifier of richLongRunningOperation
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get operations from shares
        api_response = api_instance.share_list_get_operation(shared_drive_item_id, rich_long_running_operation_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **rich_long_running_operation_id** | **str**| The unique identifier of richLongRunningOperation | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphRichLongRunningOperation**](MicrosoftGraphRichLongRunningOperation.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_get_subscription**
> MicrosoftGraphSubscription share_list_get_subscription(shared_drive_item_id, subscription_id, select=select, expand=expand)

Get subscriptions from shares

The set of subscriptions on the list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_subscription import MicrosoftGraphSubscription
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get subscriptions from shares
        api_response = api_instance.share_list_get_subscription(shared_drive_item_id, subscription_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_get_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_get_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **subscription_id** | **str**| The unique identifier of subscription | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphSubscription**](MicrosoftGraphSubscription.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_create_document_set_version**
> MicrosoftGraphDocumentSetVersion share_list_item_create_document_set_version(shared_drive_item_id, list_item_id, microsoft_graph_document_set_version)

Create new navigation property to documentSetVersions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_document_set_version = msgraph_client.generated.MicrosoftGraphDocumentSetVersion() # MicrosoftGraphDocumentSetVersion | New navigation property

    try:
        # Create new navigation property to documentSetVersions for shares
        api_response = api_instance.share_list_item_create_document_set_version(shared_drive_item_id, list_item_id, microsoft_graph_document_set_version)
        print("The response of SharesListApi->share_list_item_create_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_create_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **microsoft_graph_document_set_version** | [**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)| New navigation property | 

### Return type

[**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_create_link**
> MicrosoftGraphPermission share_list_item_create_link(shared_drive_item_id, list_item_id, drive_item_list_item_create_link_request)

Invoke action createLink

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.drive_item_list_item_create_link_request import DriveItemListItemCreateLinkRequest
from msgraph_client.generated.models.microsoft_graph_permission import MicrosoftGraphPermission
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    drive_item_list_item_create_link_request = msgraph_client.generated.DriveItemListItemCreateLinkRequest() # DriveItemListItemCreateLinkRequest | Action parameters

    try:
        # Invoke action createLink
        api_response = api_instance.share_list_item_create_link(shared_drive_item_id, list_item_id, drive_item_list_item_create_link_request)
        print("The response of SharesListApi->share_list_item_create_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_create_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **drive_item_list_item_create_link_request** | [**DriveItemListItemCreateLinkRequest**](DriveItemListItemCreateLinkRequest.md)| Action parameters | 

### Return type

[**MicrosoftGraphPermission**](MicrosoftGraphPermission.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_create_version**
> MicrosoftGraphListItemVersion share_list_item_create_version(shared_drive_item_id, list_item_id, microsoft_graph_list_item_version)

Create new navigation property to versions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_list_item_version = msgraph_client.generated.MicrosoftGraphListItemVersion() # MicrosoftGraphListItemVersion | New navigation property

    try:
        # Create new navigation property to versions for shares
        api_response = api_instance.share_list_item_create_version(shared_drive_item_id, list_item_id, microsoft_graph_list_item_version)
        print("The response of SharesListApi->share_list_item_create_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_create_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **microsoft_graph_list_item_version** | [**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)| New navigation property | 

### Return type

[**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Created navigation property. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_created_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get mailboxSettings property value

Settings for the primary mailbox of the signed-in user. You can get or update settings for sending automatic replies to incoming messages, locale, and time zone. Returned only on $select.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_list_item_created_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_created_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_created_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Entity result. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_created_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_list_item_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get serviceProvisioningErrors property value

Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.  Supports $filter (eq, not, for isResolved and serviceInstance).

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error_collection_response import MicrosoftGraphServiceProvisioningErrorCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get serviceProvisioningErrors property value
        api_response = api_instance.share_list_item_created_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_created_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_created_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphServiceProvisioningErrorCollectionResponse**](MicrosoftGraphServiceProvisioningErrorCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count**
> int share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_created_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_created_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, list_item_id, microsoft_graph_mailbox_settings)

Update property mailboxSettings value.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_list_item_created_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, list_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesListApi->share_list_item_created_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_created_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **microsoft_graph_mailbox_settings** | [**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)| New property values | 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_delete_document_set_version**
> share_list_item_delete_document_set_version(shared_drive_item_id, list_item_id, document_set_version_id, if_match=if_match)

Delete navigation property documentSetVersions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property documentSetVersions for shares
        api_instance.share_list_item_delete_document_set_version(shared_drive_item_id, list_item_id, document_set_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_delete_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_delete_drive_item_content**
> share_list_item_delete_drive_item_content(shared_drive_item_id, list_item_id, if_match=if_match)

Delete content for the navigation property driveItem in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete content for the navigation property driveItem in shares
        api_instance.share_list_item_delete_drive_item_content(shared_drive_item_id, list_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_delete_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_delete_field**
> share_list_item_delete_field(shared_drive_item_id, list_item_id, if_match=if_match)

Delete navigation property fields for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for shares
        api_instance.share_list_item_delete_field(shared_drive_item_id, list_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_delete_version**
> share_list_item_delete_version(shared_drive_item_id, list_item_id, list_item_version_id, if_match=if_match)

Delete navigation property versions for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property versions for shares
        api_instance.share_list_item_delete_version(shared_drive_item_id, list_item_id, list_item_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_delete_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_delta1**
> CollectionOfListItem share_list_item_delta1(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function delta

Get newly created, updated, or deleted list items without having to perform a full read of the entire items collection. Your app begins by calling delta without any parameters.
The service starts enumerating the hierarchy of the list, returning pages of items, and either an @odata.nextLink or an @odata.deltaLink.
Your app should continue calling with the @odata.nextLink until you see an @odata.deltaLink returned. After you received all the changes, you can apply them to your local state.
To check for changes in the future, call delta again with the @odata.deltaLink from the previous response. The delta feed shows the latest state for each item, not each change. If an item was renamed twice, it only shows up once, with its latest name.
The same item might appear more than once in a delta feed, for various reasons. You should use the last occurrence you see. Items with this property should be removed from your local state.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_list_item import CollectionOfListItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function delta
        api_response = api_instance.share_list_item_delta1(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListApi->share_list_item_delta1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_delta1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfListItem**](CollectionOfListItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_delta2**
> CollectionOfListItem share_list_item_delta2(shared_drive_item_id, token, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function delta

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_list_item import CollectionOfListItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    token = 'token_example' # str | Usage: token='{token}'
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function delta
        api_response = api_instance.share_list_item_delta2(shared_drive_item_id, token, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListApi->share_list_item_delta2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_delta2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **token** | **str**| Usage: token&#x3D;&#39;{token}&#39; | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfListItem**](CollectionOfListItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_document_set_version_delete_field**
> share_list_item_document_set_version_delete_field(shared_drive_item_id, list_item_id, document_set_version_id, if_match=if_match)

Delete navigation property fields for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for shares
        api_instance.share_list_item_document_set_version_delete_field(shared_drive_item_id, list_item_id, document_set_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_document_set_version_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_document_set_version_get_count**
> int share_list_item_document_set_version_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_document_set_version_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_item_document_set_version_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_document_set_version_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_document_set_version_get_field**
> MicrosoftGraphFieldValueSet share_list_item_document_set_version_get_field(shared_drive_item_id, list_item_id, document_set_version_id, select=select, expand=expand)

Get fields from shares

A collection of the fields and values for this version of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from shares
        api_response = api_instance.share_list_item_document_set_version_get_field(shared_drive_item_id, list_item_id, document_set_version_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_document_set_version_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_document_set_version_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_document_set_version_restore**
> share_list_item_document_set_version_restore(shared_drive_item_id, list_item_id, document_set_version_id)

Invoke action restore

Restore a document set version.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion

    try:
        # Invoke action restore
        api_instance.share_list_item_document_set_version_restore(shared_drive_item_id, list_item_id, document_set_version_id)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_document_set_version_restore: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_document_set_version_update_field**
> MicrosoftGraphFieldValueSet share_list_item_document_set_version_update_field(shared_drive_item_id, list_item_id, document_set_version_id, microsoft_graph_field_value_set)

Update the navigation property fields in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in shares
        api_response = api_instance.share_list_item_document_set_version_update_field(shared_drive_item_id, list_item_id, document_set_version_id, microsoft_graph_field_value_set)
        print("The response of SharesListApi->share_list_item_document_set_version_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_document_set_version_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **microsoft_graph_field_value_set** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)| New navigation property values | 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_activities_graph_b_pre_interval1**
> CollectionOfItemActivityStat share_list_item_get_activities_graph_b_pre_interval1(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function getActivitiesByInterval

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_item_activity_stat import CollectionOfItemActivityStat
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function getActivitiesByInterval
        api_response = api_instance.share_list_item_get_activities_graph_b_pre_interval1(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListApi->share_list_item_get_activities_graph_b_pre_interval1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_activities_graph_b_pre_interval1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfItemActivityStat**](CollectionOfItemActivityStat.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_activities_graph_b_pre_interval2**
> CollectionOfItemActivityStat share_list_item_get_activities_graph_b_pre_interval2(shared_drive_item_id, list_item_id, start_date_time, end_date_time, interval, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

Invoke function getActivitiesByInterval

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.collection_of_item_activity_stat import CollectionOfItemActivityStat
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    start_date_time = 'start_date_time_example' # str | Usage: startDateTime='{startDateTime}'
    end_date_time = 'end_date_time_example' # str | Usage: endDateTime='{endDateTime}'
    interval = 'interval_example' # str | Usage: interval='{interval}'
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Invoke function getActivitiesByInterval
        api_response = api_instance.share_list_item_get_activities_graph_b_pre_interval2(shared_drive_item_id, list_item_id, start_date_time, end_date_time, interval, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of SharesListApi->share_list_item_get_activities_graph_b_pre_interval2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_activities_graph_b_pre_interval2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **start_date_time** | **str**| Usage: startDateTime&#x3D;&#39;{startDateTime}&#39; | 
 **end_date_time** | **str**| Usage: endDateTime&#x3D;&#39;{endDateTime}&#39; | 
 **interval** | **str**| Usage: interval&#x3D;&#39;{interval}&#39; | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**CollectionOfItemActivityStat**](CollectionOfItemActivityStat.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_analytic**
> MicrosoftGraphItemAnalytics share_list_item_get_analytic(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get analytics from shares

Analytics about the view activities that took place on this item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_item_analytics import MicrosoftGraphItemAnalytics
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get analytics from shares
        api_response = api_instance.share_list_item_get_analytic(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_analytic:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_analytic: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphItemAnalytics**](MicrosoftGraphItemAnalytics.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_created_graph_b_pre_user**
> MicrosoftGraphUser share_list_item_get_created_graph_b_pre_user(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get createdByUser from shares

Identity of the user who created the item. Read-only.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_user import MicrosoftGraphUser
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get createdByUser from shares
        api_response = api_instance.share_list_item_get_created_graph_b_pre_user(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_created_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_created_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphUser**](MicrosoftGraphUser.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_document_set_version**
> MicrosoftGraphDocumentSetVersion share_list_item_get_document_set_version(shared_drive_item_id, list_item_id, document_set_version_id, select=select, expand=expand)

Get documentSetVersions from shares

Version information for a document set version created by a user.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get documentSetVersions from shares
        api_response = api_instance.share_list_item_get_document_set_version(shared_drive_item_id, list_item_id, document_set_version_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_drive_item**
> MicrosoftGraphDriveItem share_list_item_get_drive_item(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get driveItem from shares

For document libraries, the driveItem relationship exposes the listItem as a driveItem

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get driveItem from shares
        api_response = api_instance.share_list_item_get_drive_item(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_drive_item_content**
> bytearray share_list_item_get_drive_item_content(shared_drive_item_id, list_item_id, format=format)

Get content for the navigation property driveItem from shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    format = 'format_example' # str | Format of the content (optional)

    try:
        # Get content for the navigation property driveItem from shares
        api_response = api_instance.share_list_item_get_drive_item_content(shared_drive_item_id, list_item_id, format=format)
        print("The response of SharesListApi->share_list_item_get_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **format** | **str**| Format of the content | [optional] 

### Return type

**bytearray**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/octet-stream, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved media content |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_field**
> MicrosoftGraphFieldValueSet share_list_item_get_field(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get fields from shares

The values of the columns set on this list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from shares
        api_response = api_instance.share_list_item_get_field(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_last_modified_graph_b_pre_user**
> MicrosoftGraphUser share_list_item_get_last_modified_graph_b_pre_user(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get lastModifiedByUser from shares

Identity of the user who last modified the item. Read-only.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_user import MicrosoftGraphUser
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get lastModifiedByUser from shares
        api_response = api_instance.share_list_item_get_last_modified_graph_b_pre_user(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_last_modified_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_last_modified_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphUser**](MicrosoftGraphUser.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_get_version**
> MicrosoftGraphListItemVersion share_list_item_get_version(shared_drive_item_id, list_item_id, list_item_version_id, select=select, expand=expand)

Get versions from shares

The list of previous versions of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get versions from shares
        api_response = api_instance.share_list_item_get_version(shared_drive_item_id, list_item_id, list_item_version_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_get_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_get_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, list_item_id, select=select, expand=expand)

Get mailboxSettings property value

Settings for the primary mailbox of the signed-in user. You can get or update settings for sending automatic replies to incoming messages, locale, and time zone. Returned only on $select.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, list_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_last_modified_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Entity result. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get serviceProvisioningErrors property value

Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.  Supports $filter (eq, not, for isResolved and serviceInstance).

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error_collection_response import MicrosoftGraphServiceProvisioningErrorCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get serviceProvisioningErrors property value
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphServiceProvisioningErrorCollectionResponse**](MicrosoftGraphServiceProvisioningErrorCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count**
> int share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, list_item_id, microsoft_graph_mailbox_settings)

Update property mailboxSettings value.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, list_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesListApi->share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_last_modified_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **microsoft_graph_mailbox_settings** | [**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)| New property values | 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_list_document_set_version**
> MicrosoftGraphDocumentSetVersionCollectionResponse share_list_item_list_document_set_version(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get documentSetVersions from shares

Version information for a document set version created by a user.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version_collection_response import MicrosoftGraphDocumentSetVersionCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get documentSetVersions from shares
        api_response = api_instance.share_list_item_list_document_set_version(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_list_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_list_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphDocumentSetVersionCollectionResponse**](MicrosoftGraphDocumentSetVersionCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_list_version**
> MicrosoftGraphListItemVersionCollectionResponse share_list_item_list_version(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get versions from shares

The list of previous versions of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version_collection_response import MicrosoftGraphListItemVersionCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get versions from shares
        api_response = api_instance.share_list_item_list_version(shared_drive_item_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_list_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_list_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphListItemVersionCollectionResponse**](MicrosoftGraphListItemVersionCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_set_drive_item_content**
> MicrosoftGraphDriveItem share_list_item_set_drive_item_content(shared_drive_item_id, list_item_id, body)

Update content for the navigation property driveItem in shares

The content stream, if the item represents a file.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_drive_item import MicrosoftGraphDriveItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    body = None # bytearray | New media content.

    try:
        # Update content for the navigation property driveItem in shares
        api_response = api_instance.share_list_item_set_drive_item_content(shared_drive_item_id, list_item_id, body)
        print("The response of SharesListApi->share_list_item_set_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_set_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **body** | **bytearray**| New media content. | 

### Return type

[**MicrosoftGraphDriveItem**](MicrosoftGraphDriveItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/octet-stream
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_update_document_set_version**
> MicrosoftGraphDocumentSetVersion share_list_item_update_document_set_version(shared_drive_item_id, list_item_id, document_set_version_id, microsoft_graph_document_set_version)

Update the navigation property documentSetVersions in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_document_set_version import MicrosoftGraphDocumentSetVersion
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    microsoft_graph_document_set_version = msgraph_client.generated.MicrosoftGraphDocumentSetVersion() # MicrosoftGraphDocumentSetVersion | New navigation property values

    try:
        # Update the navigation property documentSetVersions in shares
        api_response = api_instance.share_list_item_update_document_set_version(shared_drive_item_id, list_item_id, document_set_version_id, microsoft_graph_document_set_version)
        print("The response of SharesListApi->share_list_item_update_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_update_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **document_set_version_id** | **str**| The unique identifier of documentSetVersion | 
 **microsoft_graph_document_set_version** | [**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)| New navigation property values | 

### Return type

[**MicrosoftGraphDocumentSetVersion**](MicrosoftGraphDocumentSetVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_update_field**
> MicrosoftGraphFieldValueSet share_list_item_update_field(shared_drive_item_id, list_item_id, microsoft_graph_field_value_set)

Update the navigation property fields in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in shares
        api_response = api_instance.share_list_item_update_field(shared_drive_item_id, list_item_id, microsoft_graph_field_value_set)
        print("The response of SharesListApi->share_list_item_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **microsoft_graph_field_value_set** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)| New navigation property values | 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_update_version**
> MicrosoftGraphListItemVersion share_list_item_update_version(shared_drive_item_id, list_item_id, list_item_version_id, microsoft_graph_list_item_version)

Update the navigation property versions in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_version import MicrosoftGraphListItemVersion
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    microsoft_graph_list_item_version = msgraph_client.generated.MicrosoftGraphListItemVersion() # MicrosoftGraphListItemVersion | New navigation property values

    try:
        # Update the navigation property versions in shares
        api_response = api_instance.share_list_item_update_version(shared_drive_item_id, list_item_id, list_item_version_id, microsoft_graph_list_item_version)
        print("The response of SharesListApi->share_list_item_update_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_update_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **microsoft_graph_list_item_version** | [**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)| New navigation property values | 

### Return type

[**MicrosoftGraphListItemVersion**](MicrosoftGraphListItemVersion.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_version_delete_field**
> share_list_item_version_delete_field(shared_drive_item_id, list_item_id, list_item_version_id, if_match=if_match)

Delete navigation property fields for shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for shares
        api_instance.share_list_item_version_delete_field(shared_drive_item_id, list_item_id, list_item_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_version_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **if_match** | **str**| ETag | [optional] 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_version_get_count**
> int share_list_item_version_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_item_version_get_count(shared_drive_item_id, list_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_item_version_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_version_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_version_get_field**
> MicrosoftGraphFieldValueSet share_list_item_version_get_field(shared_drive_item_id, list_item_id, list_item_version_id, select=select, expand=expand)

Get fields from shares

A collection of the fields and values for this version of the list item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from shares
        api_response = api_instance.share_list_item_version_get_field(shared_drive_item_id, list_item_id, list_item_version_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_item_version_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_version_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved navigation property |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_version_restore_version**
> share_list_item_version_restore_version(shared_drive_item_id, list_item_id, list_item_version_id)

Invoke action restoreVersion

Restore a previous version of a ListItem to be the current version. This will create a new version with the contents of the previous version, but preserves all existing versions of the item.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion

    try:
        # Invoke action restoreVersion
        api_instance.share_list_item_version_restore_version(shared_drive_item_id, list_item_id, list_item_version_id)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_version_restore_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_item_version_update_field**
> MicrosoftGraphFieldValueSet share_list_item_version_update_field(shared_drive_item_id, list_item_id, list_item_version_id, microsoft_graph_field_value_set)

Update the navigation property fields in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_field_value_set import MicrosoftGraphFieldValueSet
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in shares
        api_response = api_instance.share_list_item_version_update_field(shared_drive_item_id, list_item_id, list_item_version_id, microsoft_graph_field_value_set)
        print("The response of SharesListApi->share_list_item_version_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_item_version_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **list_item_version_id** | **str**| The unique identifier of listItemVersion | 
 **microsoft_graph_field_value_set** | [**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)| New navigation property values | 

### Return type

[**MicrosoftGraphFieldValueSet**](MicrosoftGraphFieldValueSet.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_last_modified_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)

Get mailboxSettings property value

Settings for the primary mailbox of the signed-in user. You can get or update settings for sending automatic replies to incoming messages, locale, and time zone. Returned only on $select.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.share_list_last_modified_graph_b_pre_user_get_mailbox_setting(shared_drive_item_id, select=select, expand=expand)
        print("The response of SharesListApi->share_list_last_modified_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_last_modified_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Entity result. |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_last_modified_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse share_list_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get serviceProvisioningErrors property value

Errors published by a federated service describing a nontransient, service-specific error regarding the properties or link from a user object.  Supports $filter (eq, not, for isResolved and serviceInstance).

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_service_provisioning_error_collection_response import MicrosoftGraphServiceProvisioningErrorCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get serviceProvisioningErrors property value
        api_response = api_instance.share_list_last_modified_graph_b_pre_user_list_service_provisioning_error(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_last_modified_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_last_modified_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphServiceProvisioningErrorCollectionResponse**](MicrosoftGraphServiceProvisioningErrorCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count**
> int share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_last_modified_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings share_list_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)

Update property mailboxSettings value.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_mailbox_settings import MicrosoftGraphMailboxSettings
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.share_list_last_modified_graph_b_pre_user_update_mailbox_setting(shared_drive_item_id, microsoft_graph_mailbox_settings)
        print("The response of SharesListApi->share_list_last_modified_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_last_modified_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_mailbox_settings** | [**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)| New property values | 

### Return type

[**MicrosoftGraphMailboxSettings**](MicrosoftGraphMailboxSettings.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_list_column**
> MicrosoftGraphColumnDefinitionCollectionResponse share_list_list_column(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columns from shares

The collection of field definitions for this list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition_collection_response import MicrosoftGraphColumnDefinitionCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from shares
        api_response = api_instance.share_list_list_column(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_list_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_list_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphColumnDefinitionCollectionResponse**](MicrosoftGraphColumnDefinitionCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_list_content_type**
> MicrosoftGraphContentTypeCollectionResponse share_list_list_content_type(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get contentTypes from shares

The collection of content types present in this list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type_collection_response import MicrosoftGraphContentTypeCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get contentTypes from shares
        api_response = api_instance.share_list_list_content_type(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_list_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_list_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphContentTypeCollectionResponse**](MicrosoftGraphContentTypeCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_list_item**
> MicrosoftGraphListItemCollectionResponse share_list_list_item(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get items from shares

All items contained in the list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item_collection_response import MicrosoftGraphListItemCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get items from shares
        api_response = api_instance.share_list_list_item(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_list_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_list_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphListItemCollectionResponse**](MicrosoftGraphListItemCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_list_operation**
> MicrosoftGraphRichLongRunningOperationCollectionResponse share_list_list_operation(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get operations from shares

The collection of long-running operations on the list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_rich_long_running_operation_collection_response import MicrosoftGraphRichLongRunningOperationCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get operations from shares
        api_response = api_instance.share_list_list_operation(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_list_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_list_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphRichLongRunningOperationCollectionResponse**](MicrosoftGraphRichLongRunningOperationCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_list_subscription**
> MicrosoftGraphSubscriptionCollectionResponse share_list_list_subscription(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get subscriptions from shares

The set of subscriptions on the list.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_subscription_collection_response import MicrosoftGraphSubscriptionCollectionResponse
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get subscriptions from shares
        api_response = api_instance.share_list_list_subscription(shared_drive_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of SharesListApi->share_list_list_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_list_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **top** | **int**| Show only the first n items | [optional] 
 **skip** | **int**| Skip the first n items | [optional] 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 
 **count** | **bool**| Include count of items | [optional] 
 **orderby** | [**List[str]**](str.md)| Order items by property values | [optional] 
 **select** | [**List[str]**](str.md)| Select properties to be returned | [optional] 
 **expand** | [**List[str]**](str.md)| Expand related entities | [optional] 

### Return type

[**MicrosoftGraphSubscriptionCollectionResponse**](MicrosoftGraphSubscriptionCollectionResponse.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Retrieved collection |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_operation_get_count**
> int share_list_operation_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_operation_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_operation_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_operation_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_subscription_get_count**
> int share_list_subscription_get_count(shared_drive_item_id, search=search, filter=filter)

Get the number of the resource

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.share_list_subscription_get_count(shared_drive_item_id, search=search, filter=filter)
        print("The response of SharesListApi->share_list_subscription_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_subscription_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **search** | **str**| Search items by search phrases | [optional] 
 **filter** | **str**| Filter items by property values | [optional] 

### Return type

**int**

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: text/plain, application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | The count of the resource |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_subscription_reauthorize**
> share_list_subscription_reauthorize(shared_drive_item_id, subscription_id)

Invoke action reauthorize

Reauthorize a subscription when you receive a reauthorizationRequired challenge.

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription

    try:
        # Invoke action reauthorize
        api_instance.share_list_subscription_reauthorize(shared_drive_item_id, subscription_id)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_subscription_reauthorize: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **subscription_id** | **str**| The unique identifier of subscription | 

### Return type

void (empty response body)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: Not defined
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_update_column**
> MicrosoftGraphColumnDefinition share_list_update_column(shared_drive_item_id, column_definition_id, microsoft_graph_column_definition)

Update the navigation property columns in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_column_definition import MicrosoftGraphColumnDefinition
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property values

    try:
        # Update the navigation property columns in shares
        api_response = api_instance.share_list_update_column(shared_drive_item_id, column_definition_id, microsoft_graph_column_definition)
        print("The response of SharesListApi->share_list_update_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_update_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **column_definition_id** | **str**| The unique identifier of columnDefinition | 
 **microsoft_graph_column_definition** | [**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)| New navigation property values | 

### Return type

[**MicrosoftGraphColumnDefinition**](MicrosoftGraphColumnDefinition.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_update_content_type**
> MicrosoftGraphContentType share_list_update_content_type(shared_drive_item_id, content_type_id, microsoft_graph_content_type)

Update the navigation property contentTypes in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_content_type import MicrosoftGraphContentType
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    microsoft_graph_content_type = msgraph_client.generated.MicrosoftGraphContentType() # MicrosoftGraphContentType | New navigation property values

    try:
        # Update the navigation property contentTypes in shares
        api_response = api_instance.share_list_update_content_type(shared_drive_item_id, content_type_id, microsoft_graph_content_type)
        print("The response of SharesListApi->share_list_update_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_update_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **content_type_id** | **str**| The unique identifier of contentType | 
 **microsoft_graph_content_type** | [**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)| New navigation property values | 

### Return type

[**MicrosoftGraphContentType**](MicrosoftGraphContentType.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_update_item**
> MicrosoftGraphListItem share_list_update_item(shared_drive_item_id, list_item_id, microsoft_graph_list_item)

Update the navigation property items in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list_item import MicrosoftGraphListItem
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_list_item = msgraph_client.generated.MicrosoftGraphListItem() # MicrosoftGraphListItem | New navigation property values

    try:
        # Update the navigation property items in shares
        api_response = api_instance.share_list_update_item(shared_drive_item_id, list_item_id, microsoft_graph_list_item)
        print("The response of SharesListApi->share_list_update_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_update_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **list_item_id** | **str**| The unique identifier of listItem | 
 **microsoft_graph_list_item** | [**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)| New navigation property values | 

### Return type

[**MicrosoftGraphListItem**](MicrosoftGraphListItem.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_update_operation**
> MicrosoftGraphRichLongRunningOperation share_list_update_operation(shared_drive_item_id, rich_long_running_operation_id, microsoft_graph_rich_long_running_operation)

Update the navigation property operations in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_rich_long_running_operation import MicrosoftGraphRichLongRunningOperation
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    rich_long_running_operation_id = 'rich_long_running_operation_id_example' # str | The unique identifier of richLongRunningOperation
    microsoft_graph_rich_long_running_operation = msgraph_client.generated.MicrosoftGraphRichLongRunningOperation() # MicrosoftGraphRichLongRunningOperation | New navigation property values

    try:
        # Update the navigation property operations in shares
        api_response = api_instance.share_list_update_operation(shared_drive_item_id, rich_long_running_operation_id, microsoft_graph_rich_long_running_operation)
        print("The response of SharesListApi->share_list_update_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_update_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **rich_long_running_operation_id** | **str**| The unique identifier of richLongRunningOperation | 
 **microsoft_graph_rich_long_running_operation** | [**MicrosoftGraphRichLongRunningOperation**](MicrosoftGraphRichLongRunningOperation.md)| New navigation property values | 

### Return type

[**MicrosoftGraphRichLongRunningOperation**](MicrosoftGraphRichLongRunningOperation.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_list_update_subscription**
> MicrosoftGraphSubscription share_list_update_subscription(shared_drive_item_id, subscription_id, microsoft_graph_subscription)

Update the navigation property subscriptions in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_subscription import MicrosoftGraphSubscription
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription
    microsoft_graph_subscription = msgraph_client.generated.MicrosoftGraphSubscription() # MicrosoftGraphSubscription | New navigation property values

    try:
        # Update the navigation property subscriptions in shares
        api_response = api_instance.share_list_update_subscription(shared_drive_item_id, subscription_id, microsoft_graph_subscription)
        print("The response of SharesListApi->share_list_update_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_list_update_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **subscription_id** | **str**| The unique identifier of subscription | 
 **microsoft_graph_subscription** | [**MicrosoftGraphSubscription**](MicrosoftGraphSubscription.md)| New navigation property values | 

### Return type

[**MicrosoftGraphSubscription**](MicrosoftGraphSubscription.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

# **share_update_list**
> MicrosoftGraphList share_update_list(shared_drive_item_id, microsoft_graph_list)

Update the navigation property list in shares

### Example

* OAuth Authentication (azureaadv2):

```python
import msgraph_client.generated
from msgraph_client.generated.models.microsoft_graph_list import MicrosoftGraphList
from msgraph_client.generated.rest import ApiException
from pprint import pprint

# Defining the host is optional and defaults to https://graph.microsoft.com/v1.0
# See configuration.py for a list of all supported configuration parameters.
configuration = msgraph_client.generated.Configuration(
    host = "https://graph.microsoft.com/v1.0"
)

# The client must configure the authentication and authorization parameters
# in accordance with the API server security policy.
# Examples for each auth method are provided below, use the example that
# satisfies your auth use case.

configuration.access_token = os.environ["ACCESS_TOKEN"]

# Enter a context with an instance of the API client
with msgraph_client.generated.ApiClient(configuration) as api_client:
    # Create an instance of the API class
    api_instance = msgraph_client.generated.SharesListApi(api_client)
    shared_drive_item_id = 'shared_drive_item_id_example' # str | The unique identifier of sharedDriveItem
    microsoft_graph_list = msgraph_client.generated.MicrosoftGraphList() # MicrosoftGraphList | New navigation property values

    try:
        # Update the navigation property list in shares
        api_response = api_instance.share_update_list(shared_drive_item_id, microsoft_graph_list)
        print("The response of SharesListApi->share_update_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling SharesListApi->share_update_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **shared_drive_item_id** | **str**| The unique identifier of sharedDriveItem | 
 **microsoft_graph_list** | [**MicrosoftGraphList**](MicrosoftGraphList.md)| New navigation property values | 

### Return type

[**MicrosoftGraphList**](MicrosoftGraphList.md)

### Authorization

[azureaadv2](../README.md#azureaadv2)

### HTTP request headers

 - **Content-Type**: application/json
 - **Accept**: application/json

### HTTP response details

| Status code | Description | Response headers |
|-------------|-------------|------------------|
**2XX** | Success |  -  |
**0** | error |  -  |

[[Back to top]](#) [[Back to API list]](../README.md#documentation-for-api-endpoints) [[Back to Model list]](../README.md#documentation-for-models) [[Back to README]](../README.md)

