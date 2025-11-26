# official AWS Lambda base image for Python 3.13
FROM public.ecr.aws/lambda/python:3.13

# copy requirements for Docker layer caching
COPY requirements.txt .

# install dependencies, use --no-cache-dir to keep final image size small
RUN pip install --no-cache-dir -r requirements.txt

# copy Datadog Lambda Extension
COPY --from=public.ecr.aws/datadog/lambda-extension:latest /opt/. /opt/

# copy our application code standard Lambda task root
COPY backend/lambdas/lambda_handler.py /var/task/
COPY backend/agents/ /var/task/agents/
COPY backend/tools/ /var/task/tools/

# set Datadog handler
CMD ["datadog_lambda.handler.handler"]

# set environment variables for Datadog
ENV DD_LAMBDA_HANDLER=lambda_handler.lambda_handler
ENV DD_SITE=datadoghq.com
ENV DD_TRACE_ENABLED=true