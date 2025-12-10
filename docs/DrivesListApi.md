# msgraph_client.generated.DrivesListApi

All URIs are relative to *https://graph.microsoft.com/v1.0*

Method | HTTP request | Description
------------- | ------------- | -------------
[**drive_delete_list**](DrivesListApi.md#drive_delete_list) | **DELETE** /drives/{drive-id}/list | Delete navigation property list for drives
[**drive_get_list**](DrivesListApi.md#drive_get_list) | **GET** /drives/{drive-id}/list | Get list from drives
[**drive_list_column_get_count**](DrivesListApi.md#drive_list_column_get_count) | **GET** /drives/{drive-id}/list/columns/$count | Get the number of the resource
[**drive_list_column_get_source_column**](DrivesListApi.md#drive_list_column_get_source_column) | **GET** /drives/{drive-id}/list/columns/{columnDefinition-id}/sourceColumn | Get sourceColumn from drives
[**drive_list_content_type_add_copy**](DrivesListApi.md#drive_list_content_type_add_copy) | **POST** /drives/{drive-id}/list/contentTypes/microsoft.graph.addCopy | Invoke action addCopy
[**drive_list_content_type_add_copy_from_content_type_hub**](DrivesListApi.md#drive_list_content_type_add_copy_from_content_type_hub) | **POST** /drives/{drive-id}/list/contentTypes/microsoft.graph.addCopyFromContentTypeHub | Invoke action addCopyFromContentTypeHub
[**drive_list_content_type_associate_graph_w_pre_hub_site**](DrivesListApi.md#drive_list_content_type_associate_graph_w_pre_hub_site) | **POST** /drives/{drive-id}/list/contentTypes/{contentType-id}/microsoft.graph.associateWithHubSites | Invoke action associateWithHubSites
[**drive_list_content_type_base_type_get_count**](DrivesListApi.md#drive_list_content_type_base_type_get_count) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/baseTypes/$count | Get the number of the resource
[**drive_list_content_type_column_get_count**](DrivesListApi.md#drive_list_content_type_column_get_count) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns/$count | Get the number of the resource
[**drive_list_content_type_column_get_source_column**](DrivesListApi.md#drive_list_content_type_column_get_source_column) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id}/sourceColumn | Get sourceColumn from drives
[**drive_list_content_type_column_link_get_count**](DrivesListApi.md#drive_list_content_type_column_link_get_count) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnLinks/$count | Get the number of the resource
[**drive_list_content_type_column_position_get_count**](DrivesListApi.md#drive_list_content_type_column_position_get_count) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnPositions/$count | Get the number of the resource
[**drive_list_content_type_copy_to_default_content_location**](DrivesListApi.md#drive_list_content_type_copy_to_default_content_location) | **POST** /drives/{drive-id}/list/contentTypes/{contentType-id}/microsoft.graph.copyToDefaultContentLocation | Invoke action copyToDefaultContentLocation
[**drive_list_content_type_create_column**](DrivesListApi.md#drive_list_content_type_create_column) | **POST** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns | Create new navigation property to columns for drives
[**drive_list_content_type_create_column_link**](DrivesListApi.md#drive_list_content_type_create_column_link) | **POST** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnLinks | Create new navigation property to columnLinks for drives
[**drive_list_content_type_delete_column**](DrivesListApi.md#drive_list_content_type_delete_column) | **DELETE** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id} | Delete navigation property columns for drives
[**drive_list_content_type_delete_column_link**](DrivesListApi.md#drive_list_content_type_delete_column_link) | **DELETE** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnLinks/{columnLink-id} | Delete navigation property columnLinks for drives
[**drive_list_content_type_get_base**](DrivesListApi.md#drive_list_content_type_get_base) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/base | Get base from drives
[**drive_list_content_type_get_base_type**](DrivesListApi.md#drive_list_content_type_get_base_type) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/baseTypes/{contentType-id1} | Get baseTypes from drives
[**drive_list_content_type_get_column**](DrivesListApi.md#drive_list_content_type_get_column) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id} | Get columns from drives
[**drive_list_content_type_get_column_link**](DrivesListApi.md#drive_list_content_type_get_column_link) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnLinks/{columnLink-id} | Get columnLinks from drives
[**drive_list_content_type_get_column_position**](DrivesListApi.md#drive_list_content_type_get_column_position) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnPositions/{columnDefinition-id} | Get columnPositions from drives
[**drive_list_content_type_get_compatible_hub_content_type**](DrivesListApi.md#drive_list_content_type_get_compatible_hub_content_type) | **GET** /drives/{drive-id}/list/contentTypes/microsoft.graph.getCompatibleHubContentTypes() | Invoke function getCompatibleHubContentTypes
[**drive_list_content_type_get_count**](DrivesListApi.md#drive_list_content_type_get_count) | **GET** /drives/{drive-id}/list/contentTypes/$count | Get the number of the resource
[**drive_list_content_type_is_published**](DrivesListApi.md#drive_list_content_type_is_published) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/microsoft.graph.isPublished() | Invoke function isPublished
[**drive_list_content_type_list_base_type**](DrivesListApi.md#drive_list_content_type_list_base_type) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/baseTypes | Get baseTypes from drives
[**drive_list_content_type_list_column**](DrivesListApi.md#drive_list_content_type_list_column) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns | Get columns from drives
[**drive_list_content_type_list_column_link**](DrivesListApi.md#drive_list_content_type_list_column_link) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnLinks | Get columnLinks from drives
[**drive_list_content_type_list_column_position**](DrivesListApi.md#drive_list_content_type_list_column_position) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnPositions | Get columnPositions from drives
[**drive_list_content_type_publish**](DrivesListApi.md#drive_list_content_type_publish) | **POST** /drives/{drive-id}/list/contentTypes/{contentType-id}/microsoft.graph.publish | Invoke action publish
[**drive_list_content_type_unpublish**](DrivesListApi.md#drive_list_content_type_unpublish) | **POST** /drives/{drive-id}/list/contentTypes/{contentType-id}/microsoft.graph.unpublish | Invoke action unpublish
[**drive_list_content_type_update_column**](DrivesListApi.md#drive_list_content_type_update_column) | **PATCH** /drives/{drive-id}/list/contentTypes/{contentType-id}/columns/{columnDefinition-id} | Update the navigation property columns in drives
[**drive_list_content_type_update_column_link**](DrivesListApi.md#drive_list_content_type_update_column_link) | **PATCH** /drives/{drive-id}/list/contentTypes/{contentType-id}/columnLinks/{columnLink-id} | Update the navigation property columnLinks in drives
[**drive_list_create_column**](DrivesListApi.md#drive_list_create_column) | **POST** /drives/{drive-id}/list/columns | Create new navigation property to columns for drives
[**drive_list_create_content_type**](DrivesListApi.md#drive_list_create_content_type) | **POST** /drives/{drive-id}/list/contentTypes | Create new navigation property to contentTypes for drives
[**drive_list_create_item**](DrivesListApi.md#drive_list_create_item) | **POST** /drives/{drive-id}/list/items | Create new navigation property to items for drives
[**drive_list_create_operation**](DrivesListApi.md#drive_list_create_operation) | **POST** /drives/{drive-id}/list/operations | Create new navigation property to operations for drives
[**drive_list_create_subscription**](DrivesListApi.md#drive_list_create_subscription) | **POST** /drives/{drive-id}/list/subscriptions | Create new navigation property to subscriptions for drives
[**drive_list_created_graph_b_pre_user_get_mailbox_setting**](DrivesListApi.md#drive_list_created_graph_b_pre_user_get_mailbox_setting) | **GET** /drives/{drive-id}/list/createdByUser/mailboxSettings | Get mailboxSettings property value
[**drive_list_created_graph_b_pre_user_list_service_provisioning_error**](DrivesListApi.md#drive_list_created_graph_b_pre_user_list_service_provisioning_error) | **GET** /drives/{drive-id}/list/createdByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**drive_list_created_graph_b_pre_user_service_provisioning_error_get_count**](DrivesListApi.md#drive_list_created_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /drives/{drive-id}/list/createdByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**drive_list_created_graph_b_pre_user_update_mailbox_setting**](DrivesListApi.md#drive_list_created_graph_b_pre_user_update_mailbox_setting) | **PATCH** /drives/{drive-id}/list/createdByUser/mailboxSettings | Update property mailboxSettings value.
[**drive_list_delete_column**](DrivesListApi.md#drive_list_delete_column) | **DELETE** /drives/{drive-id}/list/columns/{columnDefinition-id} | Delete navigation property columns for drives
[**drive_list_delete_content_type**](DrivesListApi.md#drive_list_delete_content_type) | **DELETE** /drives/{drive-id}/list/contentTypes/{contentType-id} | Delete navigation property contentTypes for drives
[**drive_list_delete_item**](DrivesListApi.md#drive_list_delete_item) | **DELETE** /drives/{drive-id}/list/items/{listItem-id} | Delete navigation property items for drives
[**drive_list_delete_operation**](DrivesListApi.md#drive_list_delete_operation) | **DELETE** /drives/{drive-id}/list/operations/{richLongRunningOperation-id} | Delete navigation property operations for drives
[**drive_list_delete_subscription**](DrivesListApi.md#drive_list_delete_subscription) | **DELETE** /drives/{drive-id}/list/subscriptions/{subscription-id} | Delete navigation property subscriptions for drives
[**drive_list_get_column**](DrivesListApi.md#drive_list_get_column) | **GET** /drives/{drive-id}/list/columns/{columnDefinition-id} | Get columns from drives
[**drive_list_get_content_type**](DrivesListApi.md#drive_list_get_content_type) | **GET** /drives/{drive-id}/list/contentTypes/{contentType-id} | Get contentTypes from drives
[**drive_list_get_created_graph_b_pre_user**](DrivesListApi.md#drive_list_get_created_graph_b_pre_user) | **GET** /drives/{drive-id}/list/createdByUser | Get createdByUser from drives
[**drive_list_get_drive**](DrivesListApi.md#drive_list_get_drive) | **GET** /drives/{drive-id}/list/drive | Get drive from drives
[**drive_list_get_item**](DrivesListApi.md#drive_list_get_item) | **GET** /drives/{drive-id}/list/items/{listItem-id} | Get items from drives
[**drive_list_get_last_modified_graph_b_pre_user**](DrivesListApi.md#drive_list_get_last_modified_graph_b_pre_user) | **GET** /drives/{drive-id}/list/lastModifiedByUser | Get lastModifiedByUser from drives
[**drive_list_get_operation**](DrivesListApi.md#drive_list_get_operation) | **GET** /drives/{drive-id}/list/operations/{richLongRunningOperation-id} | Get operations from drives
[**drive_list_get_subscription**](DrivesListApi.md#drive_list_get_subscription) | **GET** /drives/{drive-id}/list/subscriptions/{subscription-id} | Get subscriptions from drives
[**drive_list_item_create_document_set_version**](DrivesListApi.md#drive_list_item_create_document_set_version) | **POST** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions | Create new navigation property to documentSetVersions for drives
[**drive_list_item_create_link**](DrivesListApi.md#drive_list_item_create_link) | **POST** /drives/{drive-id}/list/items/{listItem-id}/microsoft.graph.createLink | Invoke action createLink
[**drive_list_item_create_version**](DrivesListApi.md#drive_list_item_create_version) | **POST** /drives/{drive-id}/list/items/{listItem-id}/versions | Create new navigation property to versions for drives
[**drive_list_item_created_graph_b_pre_user_get_mailbox_setting**](DrivesListApi.md#drive_list_item_created_graph_b_pre_user_get_mailbox_setting) | **GET** /drives/{drive-id}/list/items/{listItem-id}/createdByUser/mailboxSettings | Get mailboxSettings property value
[**drive_list_item_created_graph_b_pre_user_list_service_provisioning_error**](DrivesListApi.md#drive_list_item_created_graph_b_pre_user_list_service_provisioning_error) | **GET** /drives/{drive-id}/list/items/{listItem-id}/createdByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count**](DrivesListApi.md#drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /drives/{drive-id}/list/items/{listItem-id}/createdByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**drive_list_item_created_graph_b_pre_user_update_mailbox_setting**](DrivesListApi.md#drive_list_item_created_graph_b_pre_user_update_mailbox_setting) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/createdByUser/mailboxSettings | Update property mailboxSettings value.
[**drive_list_item_delete_document_set_version**](DrivesListApi.md#drive_list_item_delete_document_set_version) | **DELETE** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id} | Delete navigation property documentSetVersions for drives
[**drive_list_item_delete_drive_item_content**](DrivesListApi.md#drive_list_item_delete_drive_item_content) | **DELETE** /drives/{drive-id}/list/items/{listItem-id}/driveItem/content | Delete content for the navigation property driveItem in drives
[**drive_list_item_delete_field**](DrivesListApi.md#drive_list_item_delete_field) | **DELETE** /drives/{drive-id}/list/items/{listItem-id}/fields | Delete navigation property fields for drives
[**drive_list_item_delete_version**](DrivesListApi.md#drive_list_item_delete_version) | **DELETE** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id} | Delete navigation property versions for drives
[**drive_list_item_delta1**](DrivesListApi.md#drive_list_item_delta1) | **GET** /drives/{drive-id}/list/items/microsoft.graph.delta() | Invoke function delta
[**drive_list_item_delta2**](DrivesListApi.md#drive_list_item_delta2) | **GET** /drives/{drive-id}/list/items/microsoft.graph.delta(token&#x3D;&#39;{token}&#39;) | Invoke function delta
[**drive_list_item_document_set_version_delete_field**](DrivesListApi.md#drive_list_item_document_set_version_delete_field) | **DELETE** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/fields | Delete navigation property fields for drives
[**drive_list_item_document_set_version_get_count**](DrivesListApi.md#drive_list_item_document_set_version_get_count) | **GET** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/$count | Get the number of the resource
[**drive_list_item_document_set_version_get_field**](DrivesListApi.md#drive_list_item_document_set_version_get_field) | **GET** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/fields | Get fields from drives
[**drive_list_item_document_set_version_restore**](DrivesListApi.md#drive_list_item_document_set_version_restore) | **POST** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/microsoft.graph.restore | Invoke action restore
[**drive_list_item_document_set_version_update_field**](DrivesListApi.md#drive_list_item_document_set_version_update_field) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id}/fields | Update the navigation property fields in drives
[**drive_list_item_get_activities_graph_b_pre_interval1**](DrivesListApi.md#drive_list_item_get_activities_graph_b_pre_interval1) | **GET** /drives/{drive-id}/list/items/{listItem-id}/microsoft.graph.getActivitiesByInterval() | Invoke function getActivitiesByInterval
[**drive_list_item_get_activities_graph_b_pre_interval2**](DrivesListApi.md#drive_list_item_get_activities_graph_b_pre_interval2) | **GET** /drives/{drive-id}/list/items/{listItem-id}/microsoft.graph.getActivitiesByInterval(startDateTime&#x3D;&#39;{startDateTime}&#39;,endDateTime&#x3D;&#39;{endDateTime}&#39;,interval&#x3D;&#39;{interval}&#39;) | Invoke function getActivitiesByInterval
[**drive_list_item_get_analytic**](DrivesListApi.md#drive_list_item_get_analytic) | **GET** /drives/{drive-id}/list/items/{listItem-id}/analytics | Get analytics from drives
[**drive_list_item_get_count**](DrivesListApi.md#drive_list_item_get_count) | **GET** /drives/{drive-id}/list/items/$count | Get the number of the resource
[**drive_list_item_get_created_graph_b_pre_user**](DrivesListApi.md#drive_list_item_get_created_graph_b_pre_user) | **GET** /drives/{drive-id}/list/items/{listItem-id}/createdByUser | Get createdByUser from drives
[**drive_list_item_get_document_set_version**](DrivesListApi.md#drive_list_item_get_document_set_version) | **GET** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id} | Get documentSetVersions from drives
[**drive_list_item_get_drive_item**](DrivesListApi.md#drive_list_item_get_drive_item) | **GET** /drives/{drive-id}/list/items/{listItem-id}/driveItem | Get driveItem from drives
[**drive_list_item_get_drive_item_content**](DrivesListApi.md#drive_list_item_get_drive_item_content) | **GET** /drives/{drive-id}/list/items/{listItem-id}/driveItem/content | Get content for the navigation property driveItem from drives
[**drive_list_item_get_field**](DrivesListApi.md#drive_list_item_get_field) | **GET** /drives/{drive-id}/list/items/{listItem-id}/fields | Get fields from drives
[**drive_list_item_get_last_modified_graph_b_pre_user**](DrivesListApi.md#drive_list_item_get_last_modified_graph_b_pre_user) | **GET** /drives/{drive-id}/list/items/{listItem-id}/lastModifiedByUser | Get lastModifiedByUser from drives
[**drive_list_item_get_version**](DrivesListApi.md#drive_list_item_get_version) | **GET** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id} | Get versions from drives
[**drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting**](DrivesListApi.md#drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting) | **GET** /drives/{drive-id}/list/items/{listItem-id}/lastModifiedByUser/mailboxSettings | Get mailboxSettings property value
[**drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error**](DrivesListApi.md#drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error) | **GET** /drives/{drive-id}/list/items/{listItem-id}/lastModifiedByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count**](DrivesListApi.md#drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /drives/{drive-id}/list/items/{listItem-id}/lastModifiedByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting**](DrivesListApi.md#drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/lastModifiedByUser/mailboxSettings | Update property mailboxSettings value.
[**drive_list_item_list_document_set_version**](DrivesListApi.md#drive_list_item_list_document_set_version) | **GET** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions | Get documentSetVersions from drives
[**drive_list_item_list_version**](DrivesListApi.md#drive_list_item_list_version) | **GET** /drives/{drive-id}/list/items/{listItem-id}/versions | Get versions from drives
[**drive_list_item_set_drive_item_content**](DrivesListApi.md#drive_list_item_set_drive_item_content) | **PUT** /drives/{drive-id}/list/items/{listItem-id}/driveItem/content | Update content for the navigation property driveItem in drives
[**drive_list_item_update_document_set_version**](DrivesListApi.md#drive_list_item_update_document_set_version) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/documentSetVersions/{documentSetVersion-id} | Update the navigation property documentSetVersions in drives
[**drive_list_item_update_field**](DrivesListApi.md#drive_list_item_update_field) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/fields | Update the navigation property fields in drives
[**drive_list_item_update_version**](DrivesListApi.md#drive_list_item_update_version) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id} | Update the navigation property versions in drives
[**drive_list_item_version_delete_field**](DrivesListApi.md#drive_list_item_version_delete_field) | **DELETE** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/fields | Delete navigation property fields for drives
[**drive_list_item_version_get_count**](DrivesListApi.md#drive_list_item_version_get_count) | **GET** /drives/{drive-id}/list/items/{listItem-id}/versions/$count | Get the number of the resource
[**drive_list_item_version_get_field**](DrivesListApi.md#drive_list_item_version_get_field) | **GET** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/fields | Get fields from drives
[**drive_list_item_version_restore_version**](DrivesListApi.md#drive_list_item_version_restore_version) | **POST** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/microsoft.graph.restoreVersion | Invoke action restoreVersion
[**drive_list_item_version_update_field**](DrivesListApi.md#drive_list_item_version_update_field) | **PATCH** /drives/{drive-id}/list/items/{listItem-id}/versions/{listItemVersion-id}/fields | Update the navigation property fields in drives
[**drive_list_last_modified_graph_b_pre_user_get_mailbox_setting**](DrivesListApi.md#drive_list_last_modified_graph_b_pre_user_get_mailbox_setting) | **GET** /drives/{drive-id}/list/lastModifiedByUser/mailboxSettings | Get mailboxSettings property value
[**drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error**](DrivesListApi.md#drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error) | **GET** /drives/{drive-id}/list/lastModifiedByUser/serviceProvisioningErrors | Get serviceProvisioningErrors property value
[**drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count**](DrivesListApi.md#drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count) | **GET** /drives/{drive-id}/list/lastModifiedByUser/serviceProvisioningErrors/$count | Get the number of the resource
[**drive_list_last_modified_graph_b_pre_user_update_mailbox_setting**](DrivesListApi.md#drive_list_last_modified_graph_b_pre_user_update_mailbox_setting) | **PATCH** /drives/{drive-id}/list/lastModifiedByUser/mailboxSettings | Update property mailboxSettings value.
[**drive_list_list_column**](DrivesListApi.md#drive_list_list_column) | **GET** /drives/{drive-id}/list/columns | Get columns from drives
[**drive_list_list_content_type**](DrivesListApi.md#drive_list_list_content_type) | **GET** /drives/{drive-id}/list/contentTypes | Get contentTypes from drives
[**drive_list_list_item**](DrivesListApi.md#drive_list_list_item) | **GET** /drives/{drive-id}/list/items | Get items from drives
[**drive_list_list_operation**](DrivesListApi.md#drive_list_list_operation) | **GET** /drives/{drive-id}/list/operations | Get operations from drives
[**drive_list_list_subscription**](DrivesListApi.md#drive_list_list_subscription) | **GET** /drives/{drive-id}/list/subscriptions | Get subscriptions from drives
[**drive_list_operation_get_count**](DrivesListApi.md#drive_list_operation_get_count) | **GET** /drives/{drive-id}/list/operations/$count | Get the number of the resource
[**drive_list_subscription_get_count**](DrivesListApi.md#drive_list_subscription_get_count) | **GET** /drives/{drive-id}/list/subscriptions/$count | Get the number of the resource
[**drive_list_subscription_reauthorize**](DrivesListApi.md#drive_list_subscription_reauthorize) | **POST** /drives/{drive-id}/list/subscriptions/{subscription-id}/microsoft.graph.reauthorize | Invoke action reauthorize
[**drive_list_update_column**](DrivesListApi.md#drive_list_update_column) | **PATCH** /drives/{drive-id}/list/columns/{columnDefinition-id} | Update the navigation property columns in drives
[**drive_list_update_content_type**](DrivesListApi.md#drive_list_update_content_type) | **PATCH** /drives/{drive-id}/list/contentTypes/{contentType-id} | Update the navigation property contentTypes in drives
[**drive_list_update_item**](DrivesListApi.md#drive_list_update_item) | **PATCH** /drives/{drive-id}/list/items/{listItem-id} | Update the navigation property items in drives
[**drive_list_update_operation**](DrivesListApi.md#drive_list_update_operation) | **PATCH** /drives/{drive-id}/list/operations/{richLongRunningOperation-id} | Update the navigation property operations in drives
[**drive_list_update_subscription**](DrivesListApi.md#drive_list_update_subscription) | **PATCH** /drives/{drive-id}/list/subscriptions/{subscription-id} | Update the navigation property subscriptions in drives
[**drive_update_list**](DrivesListApi.md#drive_update_list) | **PATCH** /drives/{drive-id}/list | Update the navigation property list in drives


# **drive_delete_list**
> drive_delete_list(drive_id, if_match=if_match)

Delete navigation property list for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property list for drives
        api_instance.drive_delete_list(drive_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_delete_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_get_list**
> MicrosoftGraphList drive_get_list(drive_id, select=select, expand=expand)

Get list from drives

For drives in SharePoint, the underlying document library list. Read-only. Nullable.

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get list from drives
        api_response = api_instance.drive_get_list(drive_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_get_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_get_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_column_get_count**
> int drive_list_column_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_column_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_column_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_column_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_column_get_source_column**
> MicrosoftGraphColumnDefinition drive_list_column_get_source_column(drive_id, column_definition_id, select=select, expand=expand)

Get sourceColumn from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get sourceColumn from drives
        api_response = api_instance.drive_list_column_get_source_column(drive_id, column_definition_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_column_get_source_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_column_get_source_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_add_copy**
> MicrosoftGraphContentType drive_list_content_type_add_copy(drive_id, drive_list_content_type_add_copy_request)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    drive_list_content_type_add_copy_request = msgraph_client.generated.DriveListContentTypeAddCopyRequest() # DriveListContentTypeAddCopyRequest | Action parameters

    try:
        # Invoke action addCopy
        api_response = api_instance.drive_list_content_type_add_copy(drive_id, drive_list_content_type_add_copy_request)
        print("The response of DrivesListApi->drive_list_content_type_add_copy:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_add_copy: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_add_copy_from_content_type_hub**
> MicrosoftGraphContentType drive_list_content_type_add_copy_from_content_type_hub(drive_id, drive_list_content_type_add_copy_from_content_type_hub_request)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    drive_list_content_type_add_copy_from_content_type_hub_request = msgraph_client.generated.DriveListContentTypeAddCopyFromContentTypeHubRequest() # DriveListContentTypeAddCopyFromContentTypeHubRequest | Action parameters

    try:
        # Invoke action addCopyFromContentTypeHub
        api_response = api_instance.drive_list_content_type_add_copy_from_content_type_hub(drive_id, drive_list_content_type_add_copy_from_content_type_hub_request)
        print("The response of DrivesListApi->drive_list_content_type_add_copy_from_content_type_hub:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_add_copy_from_content_type_hub: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_associate_graph_w_pre_hub_site**
> drive_list_content_type_associate_graph_w_pre_hub_site(drive_id, content_type_id, drive_list_content_type_associate_graph_w_pre_hub_site_request)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    drive_list_content_type_associate_graph_w_pre_hub_site_request = msgraph_client.generated.DriveListContentTypeAssociateGraphWPreHubSiteRequest() # DriveListContentTypeAssociateGraphWPreHubSiteRequest | Action parameters

    try:
        # Invoke action associateWithHubSites
        api_instance.drive_list_content_type_associate_graph_w_pre_hub_site(drive_id, content_type_id, drive_list_content_type_associate_graph_w_pre_hub_site_request)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_associate_graph_w_pre_hub_site: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_base_type_get_count**
> int drive_list_content_type_base_type_get_count(drive_id, content_type_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_content_type_base_type_get_count(drive_id, content_type_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_content_type_base_type_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_base_type_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_column_get_count**
> int drive_list_content_type_column_get_count(drive_id, content_type_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_content_type_column_get_count(drive_id, content_type_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_content_type_column_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_column_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_column_get_source_column**
> MicrosoftGraphColumnDefinition drive_list_content_type_column_get_source_column(drive_id, content_type_id, column_definition_id, select=select, expand=expand)

Get sourceColumn from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get sourceColumn from drives
        api_response = api_instance.drive_list_content_type_column_get_source_column(drive_id, content_type_id, column_definition_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_column_get_source_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_column_get_source_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_column_link_get_count**
> int drive_list_content_type_column_link_get_count(drive_id, content_type_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_content_type_column_link_get_count(drive_id, content_type_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_content_type_column_link_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_column_link_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_column_position_get_count**
> int drive_list_content_type_column_position_get_count(drive_id, content_type_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_content_type_column_position_get_count(drive_id, content_type_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_content_type_column_position_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_column_position_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_copy_to_default_content_location**
> drive_list_content_type_copy_to_default_content_location(drive_id, content_type_id, drive_list_content_type_copy_to_default_content_location_request)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    drive_list_content_type_copy_to_default_content_location_request = msgraph_client.generated.DriveListContentTypeCopyToDefaultContentLocationRequest() # DriveListContentTypeCopyToDefaultContentLocationRequest | Action parameters

    try:
        # Invoke action copyToDefaultContentLocation
        api_instance.drive_list_content_type_copy_to_default_content_location(drive_id, content_type_id, drive_list_content_type_copy_to_default_content_location_request)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_copy_to_default_content_location: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_create_column**
> MicrosoftGraphColumnDefinition drive_list_content_type_create_column(drive_id, content_type_id, microsoft_graph_column_definition)

Create new navigation property to columns for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property

    try:
        # Create new navigation property to columns for drives
        api_response = api_instance.drive_list_content_type_create_column(drive_id, content_type_id, microsoft_graph_column_definition)
        print("The response of DrivesListApi->drive_list_content_type_create_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_create_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_create_column_link**
> MicrosoftGraphColumnLink drive_list_content_type_create_column_link(drive_id, content_type_id, microsoft_graph_column_link)

Create new navigation property to columnLinks for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    microsoft_graph_column_link = msgraph_client.generated.MicrosoftGraphColumnLink() # MicrosoftGraphColumnLink | New navigation property

    try:
        # Create new navigation property to columnLinks for drives
        api_response = api_instance.drive_list_content_type_create_column_link(drive_id, content_type_id, microsoft_graph_column_link)
        print("The response of DrivesListApi->drive_list_content_type_create_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_create_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_delete_column**
> drive_list_content_type_delete_column(drive_id, content_type_id, column_definition_id, if_match=if_match)

Delete navigation property columns for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property columns for drives
        api_instance.drive_list_content_type_delete_column(drive_id, content_type_id, column_definition_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_delete_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_delete_column_link**
> drive_list_content_type_delete_column_link(drive_id, content_type_id, column_link_id, if_match=if_match)

Delete navigation property columnLinks for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_link_id = 'column_link_id_example' # str | The unique identifier of columnLink
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property columnLinks for drives
        api_instance.drive_list_content_type_delete_column_link(drive_id, content_type_id, column_link_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_delete_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_base**
> MicrosoftGraphContentType drive_list_content_type_get_base(drive_id, content_type_id, select=select, expand=expand)

Get base from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get base from drives
        api_response = api_instance.drive_list_content_type_get_base(drive_id, content_type_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_get_base:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_base: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_base_type**
> MicrosoftGraphContentType drive_list_content_type_get_base_type(drive_id, content_type_id, content_type_id1, select=select, expand=expand)

Get baseTypes from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    content_type_id1 = 'content_type_id1_example' # str | The unique identifier of contentType
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get baseTypes from drives
        api_response = api_instance.drive_list_content_type_get_base_type(drive_id, content_type_id, content_type_id1, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_get_base_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_base_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_column**
> MicrosoftGraphColumnDefinition drive_list_content_type_get_column(drive_id, content_type_id, column_definition_id, select=select, expand=expand)

Get columns from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from drives
        api_response = api_instance.drive_list_content_type_get_column(drive_id, content_type_id, column_definition_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_get_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_column_link**
> MicrosoftGraphColumnLink drive_list_content_type_get_column_link(drive_id, content_type_id, column_link_id, select=select, expand=expand)

Get columnLinks from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_link_id = 'column_link_id_example' # str | The unique identifier of columnLink
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columnLinks from drives
        api_response = api_instance.drive_list_content_type_get_column_link(drive_id, content_type_id, column_link_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_get_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_column_position**
> MicrosoftGraphColumnDefinition drive_list_content_type_get_column_position(drive_id, content_type_id, column_definition_id, select=select, expand=expand)

Get columnPositions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columnPositions from drives
        api_response = api_instance.drive_list_content_type_get_column_position(drive_id, content_type_id, column_definition_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_get_column_position:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_column_position: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_compatible_hub_content_type**
> CollectionOfContentType drive_list_content_type_get_compatible_hub_content_type(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_content_type_get_compatible_hub_content_type(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_get_compatible_hub_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_compatible_hub_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_get_count**
> int drive_list_content_type_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_content_type_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_content_type_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_is_published**
> DriveListContentTypeIsPublished2XXResponse drive_list_content_type_is_published(drive_id, content_type_id)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType

    try:
        # Invoke function isPublished
        api_response = api_instance.drive_list_content_type_is_published(drive_id, content_type_id)
        print("The response of DrivesListApi->drive_list_content_type_is_published:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_is_published: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_list_base_type**
> MicrosoftGraphContentTypeCollectionResponse drive_list_content_type_list_base_type(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get baseTypes from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        # Get baseTypes from drives
        api_response = api_instance.drive_list_content_type_list_base_type(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_list_base_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_list_base_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_list_column**
> MicrosoftGraphColumnDefinitionCollectionResponse drive_list_content_type_list_column(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columns from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        # Get columns from drives
        api_response = api_instance.drive_list_content_type_list_column(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_list_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_list_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_list_column_link**
> MicrosoftGraphColumnLinkCollectionResponse drive_list_content_type_list_column_link(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columnLinks from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        # Get columnLinks from drives
        api_response = api_instance.drive_list_content_type_list_column_link(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_list_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_list_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_list_column_position**
> MicrosoftGraphColumnDefinitionCollectionResponse drive_list_content_type_list_column_position(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columnPositions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        # Get columnPositions from drives
        api_response = api_instance.drive_list_content_type_list_column_position(drive_id, content_type_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_content_type_list_column_position:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_list_column_position: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_publish**
> drive_list_content_type_publish(drive_id, content_type_id)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType

    try:
        # Invoke action publish
        api_instance.drive_list_content_type_publish(drive_id, content_type_id)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_publish: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_unpublish**
> drive_list_content_type_unpublish(drive_id, content_type_id)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType

    try:
        # Invoke action unpublish
        api_instance.drive_list_content_type_unpublish(drive_id, content_type_id)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_unpublish: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_update_column**
> MicrosoftGraphColumnDefinition drive_list_content_type_update_column(drive_id, content_type_id, column_definition_id, microsoft_graph_column_definition)

Update the navigation property columns in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property values

    try:
        # Update the navigation property columns in drives
        api_response = api_instance.drive_list_content_type_update_column(drive_id, content_type_id, column_definition_id, microsoft_graph_column_definition)
        print("The response of DrivesListApi->drive_list_content_type_update_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_update_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_content_type_update_column_link**
> MicrosoftGraphColumnLink drive_list_content_type_update_column_link(drive_id, content_type_id, column_link_id, microsoft_graph_column_link)

Update the navigation property columnLinks in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    column_link_id = 'column_link_id_example' # str | The unique identifier of columnLink
    microsoft_graph_column_link = msgraph_client.generated.MicrosoftGraphColumnLink() # MicrosoftGraphColumnLink | New navigation property values

    try:
        # Update the navigation property columnLinks in drives
        api_response = api_instance.drive_list_content_type_update_column_link(drive_id, content_type_id, column_link_id, microsoft_graph_column_link)
        print("The response of DrivesListApi->drive_list_content_type_update_column_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_content_type_update_column_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_create_column**
> MicrosoftGraphColumnDefinition drive_list_create_column(drive_id, microsoft_graph_column_definition)

Create new navigation property to columns for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property

    try:
        # Create new navigation property to columns for drives
        api_response = api_instance.drive_list_create_column(drive_id, microsoft_graph_column_definition)
        print("The response of DrivesListApi->drive_list_create_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_create_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_create_content_type**
> MicrosoftGraphContentType drive_list_create_content_type(drive_id, microsoft_graph_content_type)

Create new navigation property to contentTypes for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_content_type = msgraph_client.generated.MicrosoftGraphContentType() # MicrosoftGraphContentType | New navigation property

    try:
        # Create new navigation property to contentTypes for drives
        api_response = api_instance.drive_list_create_content_type(drive_id, microsoft_graph_content_type)
        print("The response of DrivesListApi->drive_list_create_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_create_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_create_item**
> MicrosoftGraphListItem drive_list_create_item(drive_id, microsoft_graph_list_item)

Create new navigation property to items for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_list_item = msgraph_client.generated.MicrosoftGraphListItem() # MicrosoftGraphListItem | New navigation property

    try:
        # Create new navigation property to items for drives
        api_response = api_instance.drive_list_create_item(drive_id, microsoft_graph_list_item)
        print("The response of DrivesListApi->drive_list_create_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_create_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_create_operation**
> MicrosoftGraphRichLongRunningOperation drive_list_create_operation(drive_id, microsoft_graph_rich_long_running_operation)

Create new navigation property to operations for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_rich_long_running_operation = msgraph_client.generated.MicrosoftGraphRichLongRunningOperation() # MicrosoftGraphRichLongRunningOperation | New navigation property

    try:
        # Create new navigation property to operations for drives
        api_response = api_instance.drive_list_create_operation(drive_id, microsoft_graph_rich_long_running_operation)
        print("The response of DrivesListApi->drive_list_create_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_create_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_create_subscription**
> MicrosoftGraphSubscription drive_list_create_subscription(drive_id, microsoft_graph_subscription)

Create new navigation property to subscriptions for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_subscription = msgraph_client.generated.MicrosoftGraphSubscription() # MicrosoftGraphSubscription | New navigation property

    try:
        # Create new navigation property to subscriptions for drives
        api_response = api_instance.drive_list_create_subscription(drive_id, microsoft_graph_subscription)
        print("The response of DrivesListApi->drive_list_create_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_create_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_created_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_created_graph_b_pre_user_get_mailbox_setting(drive_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.drive_list_created_graph_b_pre_user_get_mailbox_setting(drive_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_created_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_created_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_created_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse drive_list_created_graph_b_pre_user_list_service_provisioning_error(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_created_graph_b_pre_user_list_service_provisioning_error(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_created_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_created_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_created_graph_b_pre_user_service_provisioning_error_get_count**
> int drive_list_created_graph_b_pre_user_service_provisioning_error_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_created_graph_b_pre_user_service_provisioning_error_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_created_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_created_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_created_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_created_graph_b_pre_user_update_mailbox_setting(drive_id, microsoft_graph_mailbox_settings)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.drive_list_created_graph_b_pre_user_update_mailbox_setting(drive_id, microsoft_graph_mailbox_settings)
        print("The response of DrivesListApi->drive_list_created_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_created_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_delete_column**
> drive_list_delete_column(drive_id, column_definition_id, if_match=if_match)

Delete navigation property columns for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property columns for drives
        api_instance.drive_list_delete_column(drive_id, column_definition_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_delete_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_delete_content_type**
> drive_list_delete_content_type(drive_id, content_type_id, if_match=if_match)

Delete navigation property contentTypes for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property contentTypes for drives
        api_instance.drive_list_delete_content_type(drive_id, content_type_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_delete_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_delete_item**
> drive_list_delete_item(drive_id, list_item_id, if_match=if_match)

Delete navigation property items for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property items for drives
        api_instance.drive_list_delete_item(drive_id, list_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_delete_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_delete_operation**
> drive_list_delete_operation(drive_id, rich_long_running_operation_id, if_match=if_match)

Delete navigation property operations for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    rich_long_running_operation_id = 'rich_long_running_operation_id_example' # str | The unique identifier of richLongRunningOperation
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property operations for drives
        api_instance.drive_list_delete_operation(drive_id, rich_long_running_operation_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_delete_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_delete_subscription**
> drive_list_delete_subscription(drive_id, subscription_id, if_match=if_match)

Delete navigation property subscriptions for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property subscriptions for drives
        api_instance.drive_list_delete_subscription(drive_id, subscription_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_delete_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_column**
> MicrosoftGraphColumnDefinition drive_list_get_column(drive_id, column_definition_id, select=select, expand=expand)

Get columns from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from drives
        api_response = api_instance.drive_list_get_column(drive_id, column_definition_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_content_type**
> MicrosoftGraphContentType drive_list_get_content_type(drive_id, content_type_id, select=select, expand=expand)

Get contentTypes from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get contentTypes from drives
        api_response = api_instance.drive_list_get_content_type(drive_id, content_type_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_created_graph_b_pre_user**
> MicrosoftGraphUser drive_list_get_created_graph_b_pre_user(drive_id, select=select, expand=expand)

Get createdByUser from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get createdByUser from drives
        api_response = api_instance.drive_list_get_created_graph_b_pre_user(drive_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_created_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_created_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_drive**
> MicrosoftGraphDrive drive_list_get_drive(drive_id, select=select, expand=expand)

Get drive from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get drive from drives
        api_response = api_instance.drive_list_get_drive(drive_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_drive:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_drive: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_item**
> MicrosoftGraphListItem drive_list_get_item(drive_id, list_item_id, select=select, expand=expand)

Get items from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get items from drives
        api_response = api_instance.drive_list_get_item(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_last_modified_graph_b_pre_user**
> MicrosoftGraphUser drive_list_get_last_modified_graph_b_pre_user(drive_id, select=select, expand=expand)

Get lastModifiedByUser from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get lastModifiedByUser from drives
        api_response = api_instance.drive_list_get_last_modified_graph_b_pre_user(drive_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_last_modified_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_last_modified_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_operation**
> MicrosoftGraphRichLongRunningOperation drive_list_get_operation(drive_id, rich_long_running_operation_id, select=select, expand=expand)

Get operations from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    rich_long_running_operation_id = 'rich_long_running_operation_id_example' # str | The unique identifier of richLongRunningOperation
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get operations from drives
        api_response = api_instance.drive_list_get_operation(drive_id, rich_long_running_operation_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_get_subscription**
> MicrosoftGraphSubscription drive_list_get_subscription(drive_id, subscription_id, select=select, expand=expand)

Get subscriptions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get subscriptions from drives
        api_response = api_instance.drive_list_get_subscription(drive_id, subscription_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_get_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_get_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_create_document_set_version**
> MicrosoftGraphDocumentSetVersion drive_list_item_create_document_set_version(drive_id, list_item_id, microsoft_graph_document_set_version)

Create new navigation property to documentSetVersions for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_document_set_version = msgraph_client.generated.MicrosoftGraphDocumentSetVersion() # MicrosoftGraphDocumentSetVersion | New navigation property

    try:
        # Create new navigation property to documentSetVersions for drives
        api_response = api_instance.drive_list_item_create_document_set_version(drive_id, list_item_id, microsoft_graph_document_set_version)
        print("The response of DrivesListApi->drive_list_item_create_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_create_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_create_link**
> MicrosoftGraphPermission drive_list_item_create_link(drive_id, list_item_id, drive_item_list_item_create_link_request)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    drive_item_list_item_create_link_request = msgraph_client.generated.DriveItemListItemCreateLinkRequest() # DriveItemListItemCreateLinkRequest | Action parameters

    try:
        # Invoke action createLink
        api_response = api_instance.drive_list_item_create_link(drive_id, list_item_id, drive_item_list_item_create_link_request)
        print("The response of DrivesListApi->drive_list_item_create_link:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_create_link: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_create_version**
> MicrosoftGraphListItemVersion drive_list_item_create_version(drive_id, list_item_id, microsoft_graph_list_item_version)

Create new navigation property to versions for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_list_item_version = msgraph_client.generated.MicrosoftGraphListItemVersion() # MicrosoftGraphListItemVersion | New navigation property

    try:
        # Create new navigation property to versions for drives
        api_response = api_instance.drive_list_item_create_version(drive_id, list_item_id, microsoft_graph_list_item_version)
        print("The response of DrivesListApi->drive_list_item_create_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_create_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_created_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_item_created_graph_b_pre_user_get_mailbox_setting(drive_id, list_item_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.drive_list_item_created_graph_b_pre_user_get_mailbox_setting(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_created_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_created_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_created_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse drive_list_item_created_graph_b_pre_user_list_service_provisioning_error(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_item_created_graph_b_pre_user_list_service_provisioning_error(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_created_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_created_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count**
> int drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count(drive_id, list_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count(drive_id, list_item_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_created_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_created_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_item_created_graph_b_pre_user_update_mailbox_setting(drive_id, list_item_id, microsoft_graph_mailbox_settings)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.drive_list_item_created_graph_b_pre_user_update_mailbox_setting(drive_id, list_item_id, microsoft_graph_mailbox_settings)
        print("The response of DrivesListApi->drive_list_item_created_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_created_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_delete_document_set_version**
> drive_list_item_delete_document_set_version(drive_id, list_item_id, document_set_version_id, if_match=if_match)

Delete navigation property documentSetVersions for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property documentSetVersions for drives
        api_instance.drive_list_item_delete_document_set_version(drive_id, list_item_id, document_set_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_delete_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_delete_drive_item_content**
> drive_list_item_delete_drive_item_content(drive_id, list_item_id, if_match=if_match)

Delete content for the navigation property driveItem in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete content for the navigation property driveItem in drives
        api_instance.drive_list_item_delete_drive_item_content(drive_id, list_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_delete_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_delete_field**
> drive_list_item_delete_field(drive_id, list_item_id, if_match=if_match)

Delete navigation property fields for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for drives
        api_instance.drive_list_item_delete_field(drive_id, list_item_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_delete_version**
> drive_list_item_delete_version(drive_id, list_item_id, list_item_version_id, if_match=if_match)

Delete navigation property versions for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property versions for drives
        api_instance.drive_list_item_delete_version(drive_id, list_item_id, list_item_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_delete_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_delta1**
> CollectionOfListItem drive_list_item_delta1(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_item_delta1(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesListApi->drive_list_item_delta1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_delta1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_delta2**
> CollectionOfListItem drive_list_item_delta2(drive_id, token, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_item_delta2(drive_id, token, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesListApi->drive_list_item_delta2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_delta2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_document_set_version_delete_field**
> drive_list_item_document_set_version_delete_field(drive_id, list_item_id, document_set_version_id, if_match=if_match)

Delete navigation property fields for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for drives
        api_instance.drive_list_item_document_set_version_delete_field(drive_id, list_item_id, document_set_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_document_set_version_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_document_set_version_get_count**
> int drive_list_item_document_set_version_get_count(drive_id, list_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_item_document_set_version_get_count(drive_id, list_item_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_item_document_set_version_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_document_set_version_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_document_set_version_get_field**
> MicrosoftGraphFieldValueSet drive_list_item_document_set_version_get_field(drive_id, list_item_id, document_set_version_id, select=select, expand=expand)

Get fields from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from drives
        api_response = api_instance.drive_list_item_document_set_version_get_field(drive_id, list_item_id, document_set_version_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_document_set_version_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_document_set_version_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_document_set_version_restore**
> drive_list_item_document_set_version_restore(drive_id, list_item_id, document_set_version_id)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion

    try:
        # Invoke action restore
        api_instance.drive_list_item_document_set_version_restore(drive_id, list_item_id, document_set_version_id)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_document_set_version_restore: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_document_set_version_update_field**
> MicrosoftGraphFieldValueSet drive_list_item_document_set_version_update_field(drive_id, list_item_id, document_set_version_id, microsoft_graph_field_value_set)

Update the navigation property fields in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in drives
        api_response = api_instance.drive_list_item_document_set_version_update_field(drive_id, list_item_id, document_set_version_id, microsoft_graph_field_value_set)
        print("The response of DrivesListApi->drive_list_item_document_set_version_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_document_set_version_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_activities_graph_b_pre_interval1**
> CollectionOfItemActivityStat drive_list_item_get_activities_graph_b_pre_interval1(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_item_get_activities_graph_b_pre_interval1(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_activities_graph_b_pre_interval1:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_activities_graph_b_pre_interval1: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_activities_graph_b_pre_interval2**
> CollectionOfItemActivityStat drive_list_item_get_activities_graph_b_pre_interval2(drive_id, list_item_id, start_date_time, end_date_time, interval, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_item_get_activities_graph_b_pre_interval2(drive_id, list_item_id, start_date_time, end_date_time, interval, top=top, skip=skip, search=search, filter=filter, count=count, select=select, orderby=orderby, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_activities_graph_b_pre_interval2:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_activities_graph_b_pre_interval2: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_analytic**
> MicrosoftGraphItemAnalytics drive_list_item_get_analytic(drive_id, list_item_id, select=select, expand=expand)

Get analytics from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get analytics from drives
        api_response = api_instance.drive_list_item_get_analytic(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_analytic:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_analytic: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_count**
> int drive_list_item_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_item_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_item_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_created_graph_b_pre_user**
> MicrosoftGraphUser drive_list_item_get_created_graph_b_pre_user(drive_id, list_item_id, select=select, expand=expand)

Get createdByUser from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get createdByUser from drives
        api_response = api_instance.drive_list_item_get_created_graph_b_pre_user(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_created_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_created_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_document_set_version**
> MicrosoftGraphDocumentSetVersion drive_list_item_get_document_set_version(drive_id, list_item_id, document_set_version_id, select=select, expand=expand)

Get documentSetVersions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get documentSetVersions from drives
        api_response = api_instance.drive_list_item_get_document_set_version(drive_id, list_item_id, document_set_version_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_drive_item**
> MicrosoftGraphDriveItem drive_list_item_get_drive_item(drive_id, list_item_id, select=select, expand=expand)

Get driveItem from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get driveItem from drives
        api_response = api_instance.drive_list_item_get_drive_item(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_drive_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_drive_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_drive_item_content**
> bytearray drive_list_item_get_drive_item_content(drive_id, list_item_id, format=format)

Get content for the navigation property driveItem from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    format = 'format_example' # str | Format of the content (optional)

    try:
        # Get content for the navigation property driveItem from drives
        api_response = api_instance.drive_list_item_get_drive_item_content(drive_id, list_item_id, format=format)
        print("The response of DrivesListApi->drive_list_item_get_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_field**
> MicrosoftGraphFieldValueSet drive_list_item_get_field(drive_id, list_item_id, select=select, expand=expand)

Get fields from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from drives
        api_response = api_instance.drive_list_item_get_field(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_last_modified_graph_b_pre_user**
> MicrosoftGraphUser drive_list_item_get_last_modified_graph_b_pre_user(drive_id, list_item_id, select=select, expand=expand)

Get lastModifiedByUser from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get lastModifiedByUser from drives
        api_response = api_instance.drive_list_item_get_last_modified_graph_b_pre_user(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_last_modified_graph_b_pre_user:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_last_modified_graph_b_pre_user: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_get_version**
> MicrosoftGraphListItemVersion drive_list_item_get_version(drive_id, list_item_id, list_item_version_id, select=select, expand=expand)

Get versions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get versions from drives
        api_response = api_instance.drive_list_item_get_version(drive_id, list_item_id, list_item_version_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_get_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_get_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting(drive_id, list_item_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting(drive_id, list_item_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count**
> int drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count(drive_id, list_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count(drive_id, list_item_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting(drive_id, list_item_id, microsoft_graph_mailbox_settings)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting(drive_id, list_item_id, microsoft_graph_mailbox_settings)
        print("The response of DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_last_modified_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_list_document_set_version**
> MicrosoftGraphDocumentSetVersionCollectionResponse drive_list_item_list_document_set_version(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get documentSetVersions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        # Get documentSetVersions from drives
        api_response = api_instance.drive_list_item_list_document_set_version(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_list_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_list_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_list_version**
> MicrosoftGraphListItemVersionCollectionResponse drive_list_item_list_version(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get versions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        # Get versions from drives
        api_response = api_instance.drive_list_item_list_version(drive_id, list_item_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_list_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_list_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_set_drive_item_content**
> MicrosoftGraphDriveItem drive_list_item_set_drive_item_content(drive_id, list_item_id, body)

Update content for the navigation property driveItem in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    body = None # bytearray | New media content.

    try:
        # Update content for the navigation property driveItem in drives
        api_response = api_instance.drive_list_item_set_drive_item_content(drive_id, list_item_id, body)
        print("The response of DrivesListApi->drive_list_item_set_drive_item_content:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_set_drive_item_content: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_update_document_set_version**
> MicrosoftGraphDocumentSetVersion drive_list_item_update_document_set_version(drive_id, list_item_id, document_set_version_id, microsoft_graph_document_set_version)

Update the navigation property documentSetVersions in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    document_set_version_id = 'document_set_version_id_example' # str | The unique identifier of documentSetVersion
    microsoft_graph_document_set_version = msgraph_client.generated.MicrosoftGraphDocumentSetVersion() # MicrosoftGraphDocumentSetVersion | New navigation property values

    try:
        # Update the navigation property documentSetVersions in drives
        api_response = api_instance.drive_list_item_update_document_set_version(drive_id, list_item_id, document_set_version_id, microsoft_graph_document_set_version)
        print("The response of DrivesListApi->drive_list_item_update_document_set_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_update_document_set_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_update_field**
> MicrosoftGraphFieldValueSet drive_list_item_update_field(drive_id, list_item_id, microsoft_graph_field_value_set)

Update the navigation property fields in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in drives
        api_response = api_instance.drive_list_item_update_field(drive_id, list_item_id, microsoft_graph_field_value_set)
        print("The response of DrivesListApi->drive_list_item_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_update_version**
> MicrosoftGraphListItemVersion drive_list_item_update_version(drive_id, list_item_id, list_item_version_id, microsoft_graph_list_item_version)

Update the navigation property versions in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    microsoft_graph_list_item_version = msgraph_client.generated.MicrosoftGraphListItemVersion() # MicrosoftGraphListItemVersion | New navigation property values

    try:
        # Update the navigation property versions in drives
        api_response = api_instance.drive_list_item_update_version(drive_id, list_item_id, list_item_version_id, microsoft_graph_list_item_version)
        print("The response of DrivesListApi->drive_list_item_update_version:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_update_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_version_delete_field**
> drive_list_item_version_delete_field(drive_id, list_item_id, list_item_version_id, if_match=if_match)

Delete navigation property fields for drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    if_match = 'if_match_example' # str | ETag (optional)

    try:
        # Delete navigation property fields for drives
        api_instance.drive_list_item_version_delete_field(drive_id, list_item_id, list_item_version_id, if_match=if_match)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_version_delete_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_version_get_count**
> int drive_list_item_version_get_count(drive_id, list_item_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_item_version_get_count(drive_id, list_item_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_item_version_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_version_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_version_get_field**
> MicrosoftGraphFieldValueSet drive_list_item_version_get_field(drive_id, list_item_id, list_item_version_id, select=select, expand=expand)

Get fields from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get fields from drives
        api_response = api_instance.drive_list_item_version_get_field(drive_id, list_item_id, list_item_version_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_item_version_get_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_version_get_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_version_restore_version**
> drive_list_item_version_restore_version(drive_id, list_item_id, list_item_version_id)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion

    try:
        # Invoke action restoreVersion
        api_instance.drive_list_item_version_restore_version(drive_id, list_item_id, list_item_version_id)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_version_restore_version: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_item_version_update_field**
> MicrosoftGraphFieldValueSet drive_list_item_version_update_field(drive_id, list_item_id, list_item_version_id, microsoft_graph_field_value_set)

Update the navigation property fields in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    list_item_version_id = 'list_item_version_id_example' # str | The unique identifier of listItemVersion
    microsoft_graph_field_value_set = msgraph_client.generated.MicrosoftGraphFieldValueSet() # MicrosoftGraphFieldValueSet | New navigation property values

    try:
        # Update the navigation property fields in drives
        api_response = api_instance.drive_list_item_version_update_field(drive_id, list_item_id, list_item_version_id, microsoft_graph_field_value_set)
        print("The response of DrivesListApi->drive_list_item_version_update_field:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_item_version_update_field: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_last_modified_graph_b_pre_user_get_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_last_modified_graph_b_pre_user_get_mailbox_setting(drive_id, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get mailboxSettings property value
        api_response = api_instance.drive_list_last_modified_graph_b_pre_user_get_mailbox_setting(drive_id, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_last_modified_graph_b_pre_user_get_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_last_modified_graph_b_pre_user_get_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error**
> MicrosoftGraphServiceProvisioningErrorCollectionResponse drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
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
        api_response = api_instance.drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_last_modified_graph_b_pre_user_list_service_provisioning_error: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count**
> int drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_last_modified_graph_b_pre_user_service_provisioning_error_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_last_modified_graph_b_pre_user_update_mailbox_setting**
> MicrosoftGraphMailboxSettings drive_list_last_modified_graph_b_pre_user_update_mailbox_setting(drive_id, microsoft_graph_mailbox_settings)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_mailbox_settings = msgraph_client.generated.MicrosoftGraphMailboxSettings() # MicrosoftGraphMailboxSettings | New property values

    try:
        # Update property mailboxSettings value.
        api_response = api_instance.drive_list_last_modified_graph_b_pre_user_update_mailbox_setting(drive_id, microsoft_graph_mailbox_settings)
        print("The response of DrivesListApi->drive_list_last_modified_graph_b_pre_user_update_mailbox_setting:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_last_modified_graph_b_pre_user_update_mailbox_setting: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_list_column**
> MicrosoftGraphColumnDefinitionCollectionResponse drive_list_list_column(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get columns from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get columns from drives
        api_response = api_instance.drive_list_list_column(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_list_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_list_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_list_content_type**
> MicrosoftGraphContentTypeCollectionResponse drive_list_list_content_type(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get contentTypes from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get contentTypes from drives
        api_response = api_instance.drive_list_list_content_type(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_list_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_list_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_list_item**
> MicrosoftGraphListItemCollectionResponse drive_list_list_item(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get items from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get items from drives
        api_response = api_instance.drive_list_list_item(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_list_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_list_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_list_operation**
> MicrosoftGraphRichLongRunningOperationCollectionResponse drive_list_list_operation(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get operations from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get operations from drives
        api_response = api_instance.drive_list_list_operation(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_list_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_list_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_list_subscription**
> MicrosoftGraphSubscriptionCollectionResponse drive_list_list_subscription(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)

Get subscriptions from drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    top = 50 # int | Show only the first n items (optional)
    skip = 56 # int | Skip the first n items (optional)
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)
    count = True # bool | Include count of items (optional)
    orderby = ['orderby_example'] # List[str] | Order items by property values (optional)
    select = ['select_example'] # List[str] | Select properties to be returned (optional)
    expand = ['expand_example'] # List[str] | Expand related entities (optional)

    try:
        # Get subscriptions from drives
        api_response = api_instance.drive_list_list_subscription(drive_id, top=top, skip=skip, search=search, filter=filter, count=count, orderby=orderby, select=select, expand=expand)
        print("The response of DrivesListApi->drive_list_list_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_list_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_operation_get_count**
> int drive_list_operation_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_operation_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_operation_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_operation_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_subscription_get_count**
> int drive_list_subscription_get_count(drive_id, search=search, filter=filter)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    search = 'search_example' # str | Search items by search phrases (optional)
    filter = 'filter_example' # str | Filter items by property values (optional)

    try:
        # Get the number of the resource
        api_response = api_instance.drive_list_subscription_get_count(drive_id, search=search, filter=filter)
        print("The response of DrivesListApi->drive_list_subscription_get_count:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_subscription_get_count: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_subscription_reauthorize**
> drive_list_subscription_reauthorize(drive_id, subscription_id)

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription

    try:
        # Invoke action reauthorize
        api_instance.drive_list_subscription_reauthorize(drive_id, subscription_id)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_subscription_reauthorize: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_update_column**
> MicrosoftGraphColumnDefinition drive_list_update_column(drive_id, column_definition_id, microsoft_graph_column_definition)

Update the navigation property columns in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    column_definition_id = 'column_definition_id_example' # str | The unique identifier of columnDefinition
    microsoft_graph_column_definition = msgraph_client.generated.MicrosoftGraphColumnDefinition() # MicrosoftGraphColumnDefinition | New navigation property values

    try:
        # Update the navigation property columns in drives
        api_response = api_instance.drive_list_update_column(drive_id, column_definition_id, microsoft_graph_column_definition)
        print("The response of DrivesListApi->drive_list_update_column:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_update_column: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_update_content_type**
> MicrosoftGraphContentType drive_list_update_content_type(drive_id, content_type_id, microsoft_graph_content_type)

Update the navigation property contentTypes in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    content_type_id = 'content_type_id_example' # str | The unique identifier of contentType
    microsoft_graph_content_type = msgraph_client.generated.MicrosoftGraphContentType() # MicrosoftGraphContentType | New navigation property values

    try:
        # Update the navigation property contentTypes in drives
        api_response = api_instance.drive_list_update_content_type(drive_id, content_type_id, microsoft_graph_content_type)
        print("The response of DrivesListApi->drive_list_update_content_type:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_update_content_type: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_update_item**
> MicrosoftGraphListItem drive_list_update_item(drive_id, list_item_id, microsoft_graph_list_item)

Update the navigation property items in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    list_item_id = 'list_item_id_example' # str | The unique identifier of listItem
    microsoft_graph_list_item = msgraph_client.generated.MicrosoftGraphListItem() # MicrosoftGraphListItem | New navigation property values

    try:
        # Update the navigation property items in drives
        api_response = api_instance.drive_list_update_item(drive_id, list_item_id, microsoft_graph_list_item)
        print("The response of DrivesListApi->drive_list_update_item:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_update_item: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_update_operation**
> MicrosoftGraphRichLongRunningOperation drive_list_update_operation(drive_id, rich_long_running_operation_id, microsoft_graph_rich_long_running_operation)

Update the navigation property operations in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    rich_long_running_operation_id = 'rich_long_running_operation_id_example' # str | The unique identifier of richLongRunningOperation
    microsoft_graph_rich_long_running_operation = msgraph_client.generated.MicrosoftGraphRichLongRunningOperation() # MicrosoftGraphRichLongRunningOperation | New navigation property values

    try:
        # Update the navigation property operations in drives
        api_response = api_instance.drive_list_update_operation(drive_id, rich_long_running_operation_id, microsoft_graph_rich_long_running_operation)
        print("The response of DrivesListApi->drive_list_update_operation:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_update_operation: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_list_update_subscription**
> MicrosoftGraphSubscription drive_list_update_subscription(drive_id, subscription_id, microsoft_graph_subscription)

Update the navigation property subscriptions in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    subscription_id = 'subscription_id_example' # str | The unique identifier of subscription
    microsoft_graph_subscription = msgraph_client.generated.MicrosoftGraphSubscription() # MicrosoftGraphSubscription | New navigation property values

    try:
        # Update the navigation property subscriptions in drives
        api_response = api_instance.drive_list_update_subscription(drive_id, subscription_id, microsoft_graph_subscription)
        print("The response of DrivesListApi->drive_list_update_subscription:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_list_update_subscription: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

# **drive_update_list**
> MicrosoftGraphList drive_update_list(drive_id, microsoft_graph_list)

Update the navigation property list in drives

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
    api_instance = msgraph_client.generated.DrivesListApi(api_client)
    drive_id = 'drive_id_example' # str | The unique identifier of drive
    microsoft_graph_list = msgraph_client.generated.MicrosoftGraphList() # MicrosoftGraphList | New navigation property values

    try:
        # Update the navigation property list in drives
        api_response = api_instance.drive_update_list(drive_id, microsoft_graph_list)
        print("The response of DrivesListApi->drive_update_list:\n")
        pprint(api_response)
    except Exception as e:
        print("Exception when calling DrivesListApi->drive_update_list: %s\n" % e)
```



### Parameters


Name | Type | Description  | Notes
------------- | ------------- | ------------- | -------------
 **drive_id** | **str**| The unique identifier of drive | 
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

