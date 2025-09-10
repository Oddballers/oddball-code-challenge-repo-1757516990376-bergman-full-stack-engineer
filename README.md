# oddball-code-challenge-repo-1757516990376-bergman-full-stack-engineer

# Coding Challenge

## Problem Description
Hello Josh, welcome to your coding challenge for the Full Stack Engineer position at Wilcore. In this challenge, you will create a simple form management system that follows the principles of modern web development using React for the front-end and Ruby on Rails for the back-end. 

Your task is to build a reusable React component that dynamically generates forms based on a provided JSON schema. The application should allow users to submit the form data, validate the input, and manage the submission workflow using a secure API built with Ruby on Rails. 

You will also need to ensure that your application adheres to accessibility standards (WCAG and Section 508).

## Requirements
1. **Frontend:**
   - Create a React component that renders a form based on a JSON schema.
   - Implement data validation for form inputs.
   - Ensure the form is compliant with accessibility standards.
   - Utilize React hooks for state management.

2. **Backend:**
   - Build a Ruby on Rails API that can handle form submissions.
   - Ensure the API validates the incoming data against the JSON schema.
   - Implement basic authentication for secure submissions.

3. **Deployment:**
   - Your application should be able to run locally using Docker.
   - Provide a simple README for setup and usage instructions.

## Technical Specifications
- **Frontend:** React (JavaScript ES6+)
- **Backend:** Ruby on Rails
- **Database:** SQLite (for simplicity)
- **Additional Libraries:**
  - For React: `react-jsonschema-form` for form generation
  - For Rails: `json-schema` gem for validation

## Evaluation Criteria
- **Functionality:** Does the form render correctly based on the JSON schema? Does the API handle submissions and validations appropriately?
- **Code Quality:** Is the code clean, well-structured, and follows best practices?
- **Accessibility:** Are accessibility standards (WCAG, Section 508) adhered to?
- **Documentation:** Is the README clear and does it provide sufficient instructions to run the application?
- **Time Management:** Was the challenge completed within the allotted time of 90 minutes?

## Submission Instructions
- Fork the provided GitHub repository and create a new branch for your work.
- After completing the challenge, push your changes and create a pull request.
- Include a brief description of your implementation in the pull request comments.

## Starter Code

### `form_component.jsx`
```javascript
import React, { useState } from 'react';
import Form from '@rjsf/core';

const FormComponent = ({ schema }) => {
    const [formData, setFormData] = useState({});

    const onSubmit = ({ formData }) => {
        fetch('http://localhost:3000/api/submit', {
            method: 'POST',
            headers: {
                'Content-Type': 'application/json',
            },
            body: JSON.stringify(formData),
        })
        .then(response => {
            if (!response.ok) {
                throw new Error('Network response was not ok');
            }
            return response.json();
        })
        .then(data => {
            console.log('Success:', data);
        })
        .catch((error) => {
            console.error('Error:', error);
        });
    };

    return (
        <Form schema={schema} formData={formData} onChange={setFormData} onSubmit={onSubmit} />
    );
};

export default FormComponent;
```

### `routes.rb`
```ruby
Rails.application.routes.draw do
  post 'api/submit', to: 'forms#submit'
end
```

### `forms_controller.rb`
```ruby
class FormsController < ApplicationController
  require 'json-schema'

  def submit
    schema = { /* JSON schema goes here */ }
    begin
      JSON::Validator.validate!(schema, params)
      render json: { message: 'Form submitted successfully!' }, status: :ok
    rescue JSON::Schema::ValidationError => e
      render json: { error: e.message }, status: :unprocessable_entity
    end
  end
end
```

### Known Issues
- The API URL may not be correctly defined.
- The JSON schema is currently empty; you will need to fill it in.
- The error handling may need improvements for user-friendly messages.

Good luck, Josh! We look forward to seeing your solution.