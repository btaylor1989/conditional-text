# Using Conditional Profiling Attributes

Conditional profiling attributes allow users to assign values to elements that control whether those elements and their content appear in a specific output. This feature is useful for generating two or more different outputs from the same source content. For example, use conditional profiling to use the same map to create a version for internal users and a version for external users.

Conditional profiling works by assigning conditional profiling attributes to the content, then using a resource called a ditaval to define what the profiling attributes do. For example, you can assign elements with conditional profiling attributes such as “internal” or “external”, then use the ditaval to define what Ixiasoft does to content with those attributes. For example, Ixiasoft can filter out all content tagged with “internal” attributes to generate a version of the document for external use. 

You can apply the attributes to topics or to elements within topics, meaning you can filter out entire topics or just portions of topics such as paragraphs or tables.

The following sections describe how to apply the conditional profiling attributes to content and how to build and configure the ditaval that defines the attributes' behavior.
