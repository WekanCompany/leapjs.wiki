# Examples

```typescript
scheduler
  .createJob(
    `Send monthly report mail out for ${new Date().toISOString()}`,
    'mailer',
    'recurring',
    data,
    undefined,
    // undefined,
    moment(Date.now())
      .add(12, 'm')
      .toDate(),
    '0 _/3 _ ? * MON-FRI',
  )
  .catch((error: any) => {
    Logger.error(error.message, '', 'Scheduler');
  });

scheduler
  .createJob(
    `Send registration mail out for ${new Date().toISOString()}`,
    'mailer',
    'once',
    data,
    moment(Date.now())
      .add(5, 'm')
      .toDate(),
  )
  .catch((error: any) => {
    Logger.error(error.message, '', 'Scheduler');
  });
```
