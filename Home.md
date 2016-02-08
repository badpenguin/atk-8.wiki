This is the fork of sintattica's atk v8.

The branch "**master**" contains atk8 with my patches applied from my own atk repo.

The branch "**atk-7**" contains the atk7 from https://github.com/atkphpframework/atk with my patches applied from my owk atk repo.

## Migration from v7

### Config

I suggest you to add:

      $config_recordlist_onclick = true;
      $config_lose_changes_warning = true;

### FieldSet

The fieldset has been changed, in v7 you wrote:

    $this->addFieldSet('task_status','[task_priority_id.label] [task_priority_id.field]', AF_HIDE_LIST  );

In v8 just use the field into the template without `.label` or `.field`:

    $this->addFieldSet('task_status','[task_priority_id]', AF_HIDE_LIST  );

To remove the label from the field now you can just add the `AF_NO_LABEL` flag to the _task_priority_id_ field.
